# Writing Go

This guide covers how to write Go in any project, at any Go version. Read this page first. The other files hold the reasons, the examples, and the cases where the other choice is right.

## Scope

[Effective Go], [Go Code Review Comments] and the [Google Go Style Guide] describe good Go in general, and nothing here replaces them. This guide picks **one direction** inside that space and states it plainly. Each rule says how firm it is, so you can tell what is settled Go practice and what is our own choice.

The failure we most want to prevent is Go that compiles but is shaped like a Java program, or like a diagram of one: ports and adapters, a service layer, a repository per entity. Signs of it:

- an interface for every dependency, declared again in every package that uses it
- a struct whose only job is to hold dependencies and forward calls
- an identifier passed as the first argument of every method, instead of a value that represents the thing
- a `XRequest`/`XResult`/`XInput` type for every call
- a package for every layer, and a domain package that knows about database columns

Neither the compiler nor the linters object. [shapes.md](shapes.md) shows each beside the direct version.

[Effective Go]: https://go.dev/doc/effective_go
[Go Code Review Comments]: https://go.dev/wiki/CodeReviewComments
[Google Go Style Guide]: https://google.github.io/styleguide/go/

## The direction

- **Model the thing, then give it methods.** The value the caller works with (a database, a transaction, a bucket, a file, a client) is a type, and operations are its methods. Methods can go on any named type: a struct, an int, a slice, a func.
- **Interfaces describe behaviour, and the smaller the better.** One method is the norm and two are common. Use the standard ones (`io.Reader`, `io.Writer`, `fmt.Stringer`, `http.Handler`, `error`) before inventing one. Declare a new interface only when different types really are used interchangeably. A dependency is not a reason.
- **Depend on concrete types.** Take `*sqlite.Store`, not a `Store` interface that mirrors it. Take a function value when you need one operation.
- **Name packages for what they provide, not by layer.** The package name is part of every name.
- **Use plain data and plain calls.** Parameters for inputs, multiple results for outputs, useful zero values, composite literals. Wire the program in `main` with a few direct calls.
- **Make errors visible values.** Return them, add context once, and give a caller something to inspect only when it needs to.
- **Keep loops as loops.**
- **Let the caller own concurrency.** Functions are synchronous, and every goroutine has someone waiting for it.
- **Test the real thing.** A temp directory, a real SQLite file, `httptest`. Fakes are for what you cannot run.

## Invariants

These rules are about correctness, not taste. Breaking one is a bug.

1. An `error` is handled, returned, or deliberately discarded. A discard needs a comment saying why it is safe, except for the cleanup calls listed in [errors.md](errors.md#cleanup-and-close) (for example read-path `Close`, `resp.Body.Close`, `tx.Rollback` after `Commit`) and writes of diagnostics to stderr or a log, where there is nowhere left to report a failure. `[crc #handle-errors]` `[g #handle-errors]`
2. Exported functions return the `error` interface, never a concrete error pointer type. A typed nil inside an interface is not `nil`. `[g #returning-errors]`
3. You can say when every goroutine you start will exit, and something waits for it or is told when it exits. `[crc #goroutine-lifetimes]`, hardened by `[house]`
4. A function that takes a `context.Context` takes it as the first parameter and does not store it in a struct. A function that starts a network, RPC or database call on a caller's behalf takes one. Lifecycle methods such as `Serve` and `Close` are the exception. `[crc #contexts]` `[g #contexts]`
5. Do not create custom Context types. `[g #custom-contexts]`
6. After a shutdown signal, the program exits within a bound it chose, such as a timeout passed to `Shutdown` or a deadline on the drain. This is the job of `main`/`run`. Library calls such as `sql.DB.Close` may block, and the program bounds them from outside. `[house]`
7. `t.Fatal`, `t.FailNow` and `t.SkipNow` are called only from the goroutine running the test. `[doc: testing]`
8. A panic used for control flow inside a package, as parsers do, never escapes that package. Panics that report API misuse are allowed; see [errors.md](errors.md#panic). `[eg #recover]` `[bp #when-to-panic]`
9. When an operation is cut short because the caller's context ended, the error it returns satisfies `errors.Is(err, ctx.Err())`. Do not hide cancellation behind `%v`. A `Run(ctx)` loop whose job is to run until cancelled has finished, not failed, and may return `nil`. RPC boundaries translate cancellation into their own status. `[house]`
10. Keys, tokens and anything secret come from `crypto/rand`, never `math/rand`. `[crc #crypto-rand]`

## Rule types and tags

- **Invariant.** Always followed. The list is above.
- **Default.** The direction we lean. Each default gives its reason and **when the other choice is right**.
- **Convention.** A mechanical rule, mostly enforced by tools. See [conventions.md](conventions.md).

Each rule is tagged with where it comes from:

| Tag | Source | Authority |
|---|---|---|
| `[crc]` | Go Code Review Comments | Go wiki, maintained |
| `[g]` | Google style, Guide and Decisions | normative |
| `[tc]` | Go Test Comments (Google readability advice on the Go wiki) | same tier as `[g]` |
| `[bp]` | Google style, Best Practices | Google: "not canonical" |
| `[eg]` | Effective Go | "not actively updated"; primary for the core idioms |
| `[prov]` | Go Proverbs (Rob Pike, 2015) | informal; quoted, not legislated |
| `[doc]` | Language spec, release notes, package documentation, Go blog | authoritative for behaviour |
| `[house]` | This guide's own choice | its reason is stated next to it |

## Going the other way

If the reason behind a default does not apply where you are, do what that reason would want, and leave one line saying why:

```go
//nolint:ireturn // picks an implementation at run time
func Open(name string) (Store, error) {
```

## Questions before finishing

1. If I delete this type, interface, package or layer and let its caller do the work, what is lost?
2. Does this interface have two implementations used by the same code, or is it a standard one? If it only exists so a package can depend on another, delete it.
3. Is the same identifier the first parameter of many functions? Then it wants to be a type.
4. Read at the call site next to its package name, does this identifier still say something?
5. Who waits for this goroutine, what stops it, and how long can stopping take?
6. If this error reaches a caller, can the caller tell what failed and decide what to do?
7. Am I doing this because the problem needs it, or because it is how it is done in another language?
8. Do `go vet` and the linters pass, and have I reviewed the `go fix -diff` output?

## Files

| File | Contents |
|---|---|
| [principles.md](principles.md) | Source authority, core values, and the constraints behind Java-shaped Go |
| [design.md](design.md) | Types and methods, interfaces, dependencies, data, packages, construction, loops, comments |
| [shapes.md](shapes.md) | Shapes to avoid, each beside the direct version |
| [errors.md](errors.md) | Wrapping, kinds of error, inspection, cleanup, logging, panic |
| [concurrency.md](concurrency.md) | Goroutine lifetimes, channel idioms, limiting, context, timeouts |
| [testing.md](testing.md) | The real dependency, comparisons, time, determinism |
| [conventions.md](conventions.md) | Mechanical naming and layout rules that need review |
| [modern.md](modern.md) | Language and library features, by Go version |
| [tooling.md](tooling.md) and [golangci.yml](golangci.yml) | Baseline tools, `go fix` policy, optional tripwires |
| [sources.md](sources.md) | Sources, places where we differ from them, and exemplar repositories |
| [eval.md](eval.md) | How this guide is tested against real output, and its history |

## Code worth imitating

The standard library (`io`, `bufio`, `net/http`, `database/sql`, `sort`, `hash`, `crypto/cipher`, `encoding`), `golang.org/x/sync`, `filippo.io/age`, `go.etcd.io/bbolt`, `tailscale.com`, `github.com/go-chi/chi`. [sources.md](sources.md#exemplars) lists what each shows and where each departs from this guide.
