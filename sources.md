# Sources

Checked on 2026-12-08. Anchors are the actual `id` attributes on each page.

## Primary

| Tag | Source |
|---|---|
| `[doc]` | [Go spec](https://go.dev/ref/spec), [release notes](https://go.dev/doc/devel/release), package documentation on pkg.go.dev |
| `[crc]` | [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments): "a laundry list of common style issues… a supplement to Effective Go" |
| `[tc]` | [Go Test Comments](https://go.dev/wiki/TestComments) |
| `[g]` | [Google Go Style Guide](https://google.github.io/styleguide/go/): [Guide](https://google.github.io/styleguide/go/guide) (canonical) and [Decisions](https://google.github.io/styleguide/go/decisions) (normative) |
| `[bp]` | Google [Best Practices](https://google.github.io/styleguide/go/best-practices) (not canonical) |
| `[eg]` | [Effective Go](https://go.dev/doc/effective_go) (not actively updated) |

Also used:
- [Go Doc Comments](https://go.dev/doc/comment)
- [Organizing a Go module](https://go.dev/doc/modules/layout)
- Go blog posts:
  - [Package names](https://go.dev/blog/package-names)
  - [Errors are values](https://go.dev/blog/errors-are-values)
  - [Working with Errors in Go 1.13](https://go.dev/blog/go1.13-errors)
  - [When To Use Generics](https://go.dev/blog/when-generics)
- [Go FAQ on testing frameworks](https://go.dev/doc/faq#testing_framework)

Secondary:
- [Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md). It recommends compile-time interface checks, which Effective Go discourages.
- [JetBrains go-modern-guidelines](https://github.com/JetBrains/go-modern-guidelines).

## Where we differ

These are the places where this guide differs from its sources, stricter or looser, and why. Everything else either follows a source or is a default with an exception stated next to it.

| Rule | Sources say | We say | Why |
|---|---|---|---|
| Returning interfaces | Google Decisions allow "command, chaining, factory, and strategy patterns" | These need a stated reason | Translated code reaches for exactly these patterns first |
| Breaking an import cycle with an interface | Google lists this as valid, with a caution | Treat the caution as the main point | Usually it means two packages are one, or a type is on the wrong side |
| Package layout by layer, DI containers, stream helpers | No position | Lean against all three, with exceptions | The main sources of Java-shaped Go |
| Interfaces in exported signatures | Keep interfaces unexported if used only internally | Once one appears in an exported signature, export it or use a func | An unexported type in an exported signature can't be named or documented |
| Assertion libraries | Test Comments: avoid. Google: banned | Avoid, but follow the repository if it already uses testify | Widely used in good projects (pebble, bbolt, raft) |
| Context errors through `%v` boundaries | `%v` at system boundaries | Within a process, cancellation stays inspectable | Callers need it to tell cancellation from failure |
| Goroutine lifetimes | Make clear when or whether they exit | Also something waits or is told | "Whether" alone permits fire-and-forget; a goroutine nobody waits for can outlive the data it uses and its errors go nowhere |
| Test hooks | Don't export test doubles or back doors | Prefer arguments and unexported fields; exported nil-default fields when callers need them | Test-only hooks become API |

## Exemplars

What each shows, and where it departs from this guide. Start from the named file; line numbers move.

| Project | Shows | Departs |
|---|---|---|
| Standard library | Consumer-side small interfaces, concrete returns, useful zero values; `database/sql` + `driver` as "interface is the product" | `io.EOF` compared with `==` by design; ~190 test files use `reflect.DeepEqual`; `sha256.New` returns `hash.Hash` |
| golang.org/x/sync | errgroup: one type, valid zero value, comment explaining why panics are not propagated; singleflight: lazy map; semaphore: `NewWeighted` because the zero value is useless | — |
| upspin | Noun packages with implementations below (`store/inprocess`); protocol interfaces in package `upspin` | Project-wide `errors.Error{Kind,…}`; `serverutil` |
| tailscale | No DI framework; `tsnet.Server` with no `New` and documented zero defaults; functional options only where rare | `tsd.System` run-time registry; `tstime.Clock`; `util/must`; "failed to" error strings |
| FiloSottile/age | Function API; two one-method plug-in interfaces with documented error contracts; one sentinel, one error type | — |
| etcd-io/bbolt | Few types (DB, Bucket, Tx, Cursor); `Open(path, mode, *Options)` with nil meaning defaults | Several internal packages; testify |
| cockroachdb/pebble | Contractual doc comments; `REQUIRES:`/`NB:` markers | testify; `internal/base` |
| go-chi/chi | Built on `http.Handler`; middleware `func(http.Handler) http.Handler`; routing state inside the standard context | `Router`: 21 methods, one implementation |
| hashicorp/raft | `Apply` returns `ApplyFuture`, consumed later by another party | testify |
| nats-io/nats-server | Flat package; lock order in `locksordering.txt` | 7,000–15,000-line files |
