# Concurrency

Java builds concurrency out of executors, futures and pools, because threads are expensive and have to be managed. Goroutines are cheap enough that the blocking call is just the normal call, and most of that machinery has no job to do.

## Synchronous by default

**Default: functions do their work and return. A caller that wants the work in the background writes `go` itself.** `[crc #synchronous-functions]`

```go
func (c *Client) Fetch(ctx context.Context, url string) (*Response, error)
```

This is trivial to call concurrently. `FetchAsync`, a variant that returns a channel, and `Fetch(url, callback)` are all awkward to call synchronously. They also hide a goroutine's lifetime and leave no obvious place for cancellation.

**The other choice is right** when the API inherently produces a stream of events or results that arrive over time. Then it may return a channel or an iterator, or take a callback, and it documents who closes or stops it. A handle that represents pending work can also be right when the result is consumed later by a different party: hashicorp/raft's `Apply` returns an `ApplyFuture`.

## Goroutine lifetimes

**Invariant 3:** you can say when every goroutine you start will exit, and something waits for it or is told when it exits. CRC asks to "make it clear when - or whether - they exit" `[crc #goroutine-lifetimes]` `[g #goroutine-lifetimes]`; requiring a waiter is our hardening `[house]`.

Long-running work takes one of three shapes. Use one of them:

1. **`Run(ctx) error` that blocks.** It returns when ctx is cancelled or a fatal error occurs. This is the default for a service loop.

   ```go
   func (p *Poller) Run(ctx context.Context) error {
   	g, ctx := errgroup.WithContext(ctx)
   	for _, ep := range p.Endpoints {
   		g.Go(func() error { return p.poll(ctx, ep) })
   	}
   	return g.Wait()
   }
   ```

2. **`Serve(l)` that blocks, plus `Shutdown(ctx)`.** This is the stdlib server shape (`http.Server`). `Shutdown` stops accepting new work and waits for work in flight until ctx expires.

   ```go
   func serve(ctx context.Context, srv *http.Server) error {
   	errc := make(chan error, 1)
   	go func() { errc <- srv.ListenAndServe() }()
   	select {
   	case err := <-errc:
   		return err
   	case <-ctx.Done():
   	}
   	shutdownCtx, cancel := context.WithTimeout(context.WithoutCancel(ctx), 10*time.Second)
   	defer cancel()
   	if err := srv.Shutdown(shutdownCtx); err != nil {
   		return err
   	}
   	if err := <-errc; !errors.Is(err, http.ErrServerClosed) {
   		return err
   	}
   	return nil
   }
   ```

3. **A constructor starts the worker, and `Close` stops it and waits.** Use this for background helpers owned by another object, such as a pool's reaper or a cache's expiry loop. Document in the constructor that it starts a goroutine.

A `Start()` that launches a loop and returns, with no `Close`, leaves two questions unanswered: who stops the loop, and where its errors go. Don't write one.

**Invariant 6: the program exits within a bound after a shutdown signal** `[house]`. "Finish what is in flight" must still end. Give the drain a context with a deadline, or a per-operation timeout. Library calls may block by design: `sql.DB.Close` waits for queries, bbolt's `Close` waits for transactions, and shape 3's `Close` waits for its worker. The bound belongs to `main`/`run`. If an operation can't be cancelled, such as a plain `io.Writer.Write`, let `run` return after the deadline and document what may be lost.

## Limiting concurrency

First decide what you are limiting. Then pick the smallest tool that does it.

| You are limiting | Tool |
|---|---|
| A known set of **tasks**, at most K running at once | `errgroup.Group` with `SetLimit(K)`. `Go` blocks while K tasks are active. The zero Group is valid. |
| **Operations** made from goroutines that live longer than one operation | A semaphore around the operation only (`semaphore.Weighted`, or a buffered channel with `select` on `ctx.Done()`). Release it before sleeping or waiting. `SetLimit` on the long-lived goroutines would cap how many of them run at all. |
| Duplicate concurrent calls for the same key | `singleflight.Group` |
| Simple fan-out where any error is handled inside each function | `sync.WaitGroup.Go` (Go ≥ 1.25). The function "must not panic" `[doc: sync]`. |

Worker-pool, executor and future types layered on top of these are rarely needed `[house]`. Add one only when a single type must own several of these concerns and be reused across packages.

## Channels and mutexes

- **A mutex protects state. A channel hands off ownership, distributes work, or signals.** Effective Go's "share memory by communicating" comes with: "This approach can be taken too far. Reference counts may be best done by putting a mutex around an integer variable" `[eg #sharing]`. A goroutine plus a channel wrapped around a map to avoid a mutex is more code and more ways to deadlock `[house]`.
- Put a mutex directly above the fields it guards, and say what it guards in a comment `[house]`.
- **The sender closes a channel**, and only when receivers need to know that no more values will come. Never close it from the receiver side. Every blocking send or receive in code that can be cancelled sits in a `select` with `<-ctx.Done()`.
- If more than one lock can be held at once, document the order in which they are taken `[house]`.

## Context

- **Invariant 4:** a function that takes a Context takes it first. A function that starts a network, RPC or database call on a caller's behalf takes one, except lifecycle methods such as `Serve` and `Close` `[crc #contexts]` `[g #contexts]`. Beyond that, "err on the side of passing a Context" for anything that can block for a time the caller can observe. `io.Reader.Read` and `os.ReadFile` show that local I/O often doesn't. A short mutex wait is not a reason to add one.
- **Invariant 4 (cont.):** don't store a Context in a struct. The exception is a method whose signature must match an existing interface `[crc #contexts]`. HTTP handlers use `r.Context()`, and tests use `t.Context()`. Closing over a ctx to build `http.Server.BaseContext` is configuration, not storage.
- **Invariant 5:** don't create custom Context types `[g #custom-contexts]`. chi's `chi.Context` is routing state kept *inside* a standard `context.Context` and read back with `chi.RouteContext(ctx)`. It does not replace the standard type.
- `ctx.Value` is for request-scoped data that crosses API boundaries, such as trace IDs. It is not a way to pass parameters `[doc: context]`.
- Work that must outlive the request, such as recording the result of a charge after the client disconnects: use `context.WithoutCancel(ctx)` and add your own timeout (Go ≥ 1.21).
- Use `WithCancelCause` and `WithTimeoutCause` when a caller may need to know why the work stopped.

## Timeouts at the edges

`[house]`, following the `net/http` documentation.

- **HTTP servers:** set at least `ReadHeaderTimeout`, which prevents slowloris attacks. Set `ReadTimeout`/`WriteTimeout`/`IdleTimeout` to suit the handlers. Limit request bodies with `http.MaxBytesReader`, and map the resulting `*http.MaxBytesError` to 413.
- **HTTP clients:** the zero `http.Client` has no timeout. Set `Timeout`, or put a deadline on every request through its context. Share one client so that connections are reused.
- **Retries:** use a bounded number of attempts, backoff with jitter, and a sleep that honours `ctx.Done()`. Retry only errors you know to be transient.
