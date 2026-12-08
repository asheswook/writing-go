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

What each project shows, and where it departs from this guide. Line numbers move, so start from the named file.

- **Standard library** (`io`, `bufio`, `net/http`, `database/sql`, `encoding/json`, `context`)
  - Small interfaces where they are consumed, concrete return types, and zero values that work.
  - `database/sql.DB` is one concrete type in front of many drivers. The `driver` package is "interface is the product".
  - Departs:
    - `io.EOF` is compared with `==` by design.
    - About 190 test files use `reflect.DeepEqual`.
    - `sha256.New` returns `hash.Hash`; newer packages such as `crypto/sha3` return concrete types.
- **golang.org/x/sync**
  - errgroup: one type, a usable zero value, and a comment explaining why panics are not propagated.
  - singleflight: a lazily initialised map.
  - semaphore: needs `NewWeighted` because its zero value has size 0, and panics on misuse.
- **upspin**
  - Top-level packages are nouns, with implementations under them (`store/inprocess`, `store/remote`).
  - Protocol interfaces live in package `upspin` because the interface is the product, so `inprocess.New()` returns `upspin.StoreServer`.
  - Departs: a project-wide `errors.Error{Kind, …}` type used by 90+ files, and a `serverutil` package.
- **tailscale**
  - No DI framework.
  - `tsnet.Server` has no `New`, and "its exported fields may be changed until the first method call".
  - Functional options only where options are rare.
  - Departs:
    - `tsd.System` is a run-time registry: `Set(any)` type-switches, and `Get` panics when unset.
    - `tstime.Clock` interface.
    - `util/must`, used mostly in `cmd/` and tests.
    - Error strings often start with "failed to".
- **FiloSottile/age**
  - The API is mostly functions.
  - Two one-method protocol interfaces, `Recipient` and `Identity`, document their error contract.
  - One sentinel and one error type.
- **etcd-io/bbolt**
  - "Only a few types… DB, Bucket, Tx, and Cursor."
  - `Open(path, mode, *Options)`, where nil means defaults.
  - Departs: several internal packages. The few-types quote is about types, not packages.
  - Uses testify.
- **cockroachdb/pebble**
  - Contractual doc comments ("always valid to pass a nil *Options").
  - `REQUIRES:` and `NB:` markers.
  - Uses testify and an `internal/base` package.
- **go-chi/chi**
  - Built on `http.Handler`.
  - Middleware is `func(http.Handler) http.Handler`.
  - `chi.Context` lives inside the standard context.
  - Departs: `Router` is a 21-method interface with one implementation.
- **hashicorp/raft**
  - `Apply` returns an `ApplyFuture`. The result is consumed later by another party, a legitimate use of a future.
  - Uses testify.
- **nats-io/nats-server**
  - Flat `package server`, with lock order documented in `locksordering.txt`.
  - Departs: files of 7,000–15,000 lines, which Google Best Practices advises against.
- **miekg/dns**: not reviewed for this guide.
