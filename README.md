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

These rules are about correctness, not taste, so they have no flip condition. Breaking one is a bug.

1. Every `error` is handled, returned, or discarded with a comment explaining why that is safe. See [errors.md](errors.md#cleanup-and-close) for `Close`.
2. Exported functions return the `error` interface, never a concrete error pointer type.
3. Every goroutine has an owner that waits for it, and a way to stop it.
4. `context.Context` is the first parameter of functions that do I/O or can block for a caller-visible time. It is not stored in structs (see [concurrency.md](concurrency.md#context) for the exceptions).
5. Do not create custom Context types.
6. Every shutdown or drain path is bounded, by a context or a timeout.
7. `t.Fatal` and `t.FailNow` are called only from the test's own goroutine.
8. Panics never cross a package boundary as a way to report errors.
9. Cancellation and deadline errors stay inspectable with `errors.Is` all the way to the caller.
10. Secrets and tokens come from `crypto/rand`, never `math/rand`.

## Rule types and tags

- **Invariant.** Always followed. The list is above.
- **Default.** The direction we lean. Each default gives its reason, what it costs to ignore, and **when the other choice is right**.
- **Convention.** A mechanical rule, mostly enforced by tools. See [conventions.md](conventions.md).

Each rule is tagged with where it comes from:

| Tag | Source | Authority |
|---|---|---|
| `[crc]` | Go Code Review Comments | Go wiki, maintained |
| `[tc]` | Go Test Comments | Go wiki, maintained |
| `[g]` | Google style, Guide and Decisions | normative |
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
| [conventions.md](conventions.md) | Mechanical naming and formatting rules, each with its enforcing tool |
| [modern.md](modern.md) | Language and library features, by Go version |
| [tooling.md](tooling.md) and [golangci.yml](golangci.yml) | Baseline tools, `go fix` policy, optional tripwires |
| [sources.md](sources.md) | Sources, places where we are stricter than they are, and exemplar repositories |
| [eval.md](eval.md) | How this guide is tested against real output |

## Code worth imitating

When you are unsure what something should look like, see how these projects do it:

- the standard library: `io`, `bufio`, `net/http`, `database/sql`, `encoding/json`, `context`
- `golang.org/x/sync`
- `filippo.io/age`
- `go.etcd.io/bbolt`
- `tailscale.com`
- `github.com/go-chi/chi`

[sources.md](sources.md) lists what each one shows, and where each one departs from this guide.
