# Writing Go

This guide covers how to write Go in any project, at any Go version. Read this page first. The other files hold the reasons, the examples, and the cases where the other choice is right.

## Scope

[Effective Go], [Go Code Review Comments] and the [Google Go Style Guide] describe good Go in general, and nothing here replaces them. This guide picks **one direction** inside that space and states it plainly. Each rule says how firm it is, so you can tell what is settled Go practice and what is our own choice.

The failure we most want to prevent is Go that compiles but is shaped like a Java program. Signs of it:

- an interface for every struct
- a package for every layer
- a getter for every field
- a framework holding it all together

People and coding agents who learned another language write this by default, and neither the compiler nor `gofmt` objects.

[Effective Go]: https://go.dev/doc/effective_go
[Go Code Review Comments]: https://go.dev/wiki/CodeReviewComments
[Google Go Style Guide]: https://google.github.io/styleguide/go/

## The direction

- **Start concrete.** Write the type and function you need. Let an abstraction appear when a second use asks for it, and let the code that needs it declare it.
- **Keep interfaces small and let the caller own them.** An interface states what a consumer needs. It is not a label that an implementation wears.
- **Choose names that read well at the call site.** The package name is part of every name, so say what a thing is, not what slot it fills in a diagram.
- **Organise packages by what they provide, not by layer.**
- **Use plain data and plain construction.** That means useful zero values, exported fields and struct literals. Pass dependencies as arguments, and do the wiring in `main` as code you can read.
- **Make errors visible values.** Return them, add context once, and let the caller who cares inspect them.
- **Keep loops as loops.** Generics and iterators are for containers and algorithms, not for writing stream pipelines.
- **Let the caller own concurrency.** Functions are synchronous, and every goroutine has someone waiting for it.
- **Write tests as ordinary Go.** Call the function, compare the result, and say what went wrong.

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
- **Default.** The direction we lean. Each default gives its reason, what it costs to ignore, and **when the other choice is right**.
- **Convention.** A mechanical rule, mostly enforced by tools. See [conventions.md](conventions.md).

Each rule is tagged with where it comes from:

| Tag | Source | Authority |
|---|---|---|
| `[crc]` | Go Code Review Comments | Go wiki, maintained |
| `[g]` | Google style, Guide and Decisions | normative |
| `[tc]` | Go Test Comments (Google readability advice on the Go wiki) | same tier as `[g]` |
| `[bp]` | Google style, Best Practices | Google: "not canonical" |
| `[eg]` | Effective Go | "not actively updated" |
| `[doc]` | Language spec, release notes, package documentation | authoritative for behaviour |
| `[house]` | This guide's own choice | its reason is stated next to it |

## Going the other way

Defaults are not laws. If the reason behind a default does not apply where you are, do what that reason would want. If the result would surprise a reader of this codebase, leave one line saying why:

```go
//nolint:ireturn // picks an implementation at run time
func Open(name string) (Store, error) {
```

A surprise that comes with a reason is information. A surprise without one leaves the next reader guessing.

When you edit code written in another style, new code can follow this guide without restyling what is around it. If the new code would stick out, matching the surrounding style and raising the question separately is also reasonable.

## Questions before finishing

1. If I delete this type, interface, package or layer and let its caller do the work, what is lost?
2. Does this interface have a consumer that needs it today, or two real implementations?
3. Read at the call site next to its package name, does this identifier still say something?
4. Who waits for this goroutine, what stops it, and how long can stopping take?
5. If this error reaches a caller, can the caller tell what failed and decide what to do?
6. Am I doing this because the problem needs it, or because it is how it is done in another language?
7. Do `go vet` and the linters pass, and have I reviewed the `go fix -diff` output?

## Files

| File | Contents |
|---|---|
| [principles.md](principles.md) | Source authority, core values, and the constraints behind Java-shaped Go |
| [design.md](design.md) | Packages, interfaces, construction, generics and loops, exported APIs, comments |
| [errors.md](errors.md) | Wrapping, kinds of error, inspection, cleanup, logging, panic |
| [concurrency.md](concurrency.md) | Goroutine lifetimes, limiting, channels, context, timeouts |
| [testing.md](testing.md) | Real dependencies versus fakes, comparisons, time, determinism |
| [conventions.md](conventions.md) | Mechanical naming and layout rules that need review (tool-enforced ones are listed by linter) |
| [modern.md](modern.md) | Language and library features, by Go version |
| [tooling.md](tooling.md) and [golangci.yml](golangci.yml) | Baseline tools, `go fix` policy, optional tripwires |
| [sources.md](sources.md) | Sources, places where we are stricter than they are, and exemplar repositories |
| [eval.md](eval.md) | How this guide is tested against real output |

## Code worth imitating

The standard library (`io`, `bufio`, `net/http`, `database/sql`, `encoding/json`, `context`), `golang.org/x/sync`, `filippo.io/age`, `go.etcd.io/bbolt`, `tailscale.com`, `github.com/go-chi/chi`. [sources.md](sources.md#exemplars) lists what each shows and where each departs from this guide.
