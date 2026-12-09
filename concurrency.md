# Concurrency

Java builds concurrency out of executors, futures and pools, because threads are expensive and have to be managed. Goroutines are cheap enough that the blocking call is just the normal call, and most of that machinery has no job to do.

## Synchronous by default

**Default: functions do their work and return. A caller that wants the work in the background writes `go` itself.** `[crc #synchronous-functions]`

```go
func (c *Client) Fetch(ctx context.Context, url string) (*Response, error)
```

This is trivial to call concurrently. `FetchAsync`, a channel-returning variant and `Fetch(url, callback)` are awkward to call synchronously and hide a goroutine's lifetime.

**The other choice is right** when the API inherently produces a stream of events or results that arrive over time. Then it may return a channel or an iterator, or take a callback, and it documents who closes or stops it. A handle that represents pending work can also be right when the result is consumed later by a different party: hashicorp/raft's `Apply` returns an `ApplyFuture`.

## Goroutine lifetimes

**Invariant 3:** you can say when every goroutine you start will exit, and something waits for it or is told when it exits. CRC asks to "make it clear when - or whether - they exit" `[crc #goroutine-lifetimes]` `[g #goroutine-lifetimes]`; requiring a waiter is our hardening `[house]`.

Long-running work takes one of three call shapes. These are shapes of a function or method, not reasons to create a `Worker`, `Supervisor` or `Manager` type: a plain function is the first choice, and a type is for state its methods maintain.

1. **A function that blocks until ctx is done** and returns. This is the default for a service loop.

   ```go
   func poll(ctx context.Context, c *http.Client, endpoints []string) error {
   	g, ctx := errgroup.WithContext(ctx)
   	for _, ep := range endpoints {
   		g.Go(func() error { return pollOne(ctx, c, ep) })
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

Don't write a `Start()` that launches a loop and returns with no `Close`: nobody stops it and its errors go nowhere.

**Invariant 6: the program exits within a bound after a shutdown signal** `[house]`. "Finish what is in flight" must still end. Give the drain a context with a deadline, or a per-operation timeout. Library calls may block by design: `sql.DB.Close` waits for queries, bbolt's `Close` waits for transactions, and shape 3's `Close` waits for its worker. The bound belongs to `main`/`run`. If an operation can't be cancelled, such as a plain `io.Writer.Write`, let `run` return after the deadline and document what may be lost.

## Limiting concurrency

First decide what you are limiting. Then pick the smallest tool that does it.

| You are limiting | Tool |
|---|---|
| A known set of **tasks**, at most K running at once | `errgroup.Group` with `SetLimit(K)`. `Go` blocks while K tasks are active. The zero Group is valid. |
| **Operations** made from goroutines that live longer than one operation | A semaphore around the operation only (`semaphore.Weighted`, or a buffered channel with `select` on `ctx.Done()`). Release it before sleeping or waiting. `SetLimit` on the long-lived goroutines would cap how many of them run at all. |
| Duplicate concurrent calls for the same key | `singleflight.Group`, when the first caller's call may serve the rest unchanged. It keys by string, runs the function in whichever caller arrived first (so that caller's cancellation affects everyone), and cannot register the call atomically with your own state. |
| Simple fan-out where any error is handled inside each function | `sync.WaitGroup.Go` (Go ≥ 1.25). The function "must not panic" `[doc: sync]`. |

Worker-pool, executor and future types layered on top of these are rarely needed `[house]`. Add one only when a single type must own several of these concerns and be reused across packages.

## Channels and mutexes

"Do not communicate by sharing memory; instead, share memory by communicating" `[eg #sharing]`. Goroutines are cheap, "little more than the allocation of stack space" `[eg #goroutines]`, so a goroutine per request or per item is normal, as long as something bounds and waits for them.

- **A mutex protects state. A channel hands off ownership, distributes work, or signals.** "This approach can be taken too far. Reference counts may be best done by putting a mutex around an integer variable" `[eg #sharing]`. "Channels orchestrate; mutexes serialize" `[prov]`. A goroutine plus a channel wrapped around a map to avoid a mutex is more code and more ways to deadlock `[house]`.
- Idioms worth knowing before reaching for a library `[eg #channels]` `[eg #chan_of_chan]` `[eg #parallel]` `[eg #leaky_buffer]`:
  - **Done signal:** `done := make(chan struct{})`; the goroutine closes it when finished.
  - **Semaphore:** a buffered channel of capacity N; send to acquire, receive to release. Acquire *before* `go`, so the loop does not create unbounded goroutines.
  - **Reply channel in a request:** a request struct carrying `reply chan Result` gives each caller its own answer path, a small RPC with no mutex.
  - **Fan out and count:** start N pieces, then receive N completions (or use `errgroup`). Size CPU-bound work by `runtime.GOMAXPROCS(0)`, not a constant.
  - **Free list:** a buffered channel with `select … default` on both ends is a bounded pool that never blocks.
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

`http.Client` and `http.Server` default to no timeouts; set them `[house]`.
