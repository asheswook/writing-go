# Sources

All sources were fetched on 2026-12-08. Anchors are the real `id` attributes of each page.

## Primary

- [Go specification](https://go.dev/ref/spec) and [release notes](https://go.dev/doc/devel/release)
- [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments): "a laundry list of common style issues… a supplement to Effective Go"
- [Go Test Comments](https://go.dev/wiki/TestComments)
- [Google Go Style Guide](https://google.github.io/styleguide/go/): Guide (canonical), Decisions (normative), Best Practices (not canonical)
- [Effective Go](https://go.dev/doc/effective_go): "not actively updated" (see [principles.md](principles.md))
- [Go Doc Comments](https://go.dev/doc/comment)
- [Organizing a Go module](https://go.dev/doc/modules/layout)
- Go blog: [Package names](https://go.dev/blog/package-names), [Errors are values](https://go.dev/blog/errors-are-values), [Working with Errors in Go 1.13](https://go.dev/blog/go1.13-errors), [When To Use Generics](https://go.dev/blog/when-generics)
- [Go FAQ, testing frameworks](https://go.dev/doc/faq#testing_framework)

## Secondary

- [Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md). Used here only for the "failed to" wording and "handle errors once". It disagrees with Effective Go on compile-time interface checks.
- [JetBrains go-modern-guidelines](https://github.com/JetBrains/go-modern-guidelines) (see [modern.md](modern.md)).

## Exemplar repositories

Each entry lists what to look at. Line numbers change over time, so start from the named file.

- **Standard library** (`io`, `bufio`, `net/http`, `database/sql`, `encoding/json`, `context`)
  - Small interfaces declared where they are consumed, concrete return types, zero values that work as-is.
  - `database/sql.DB` is one concrete type that sits in front of many drivers. The `driver` package defines the protocol interfaces, an example of "interface is the product".
- **golang.org/x/sync**
  - errgroup: one type. "A zero Group is valid". The doc comment explains why panics are not propagated.
  - singleflight: a lazily initialised map, so the zero value works.
  - semaphore: needs `NewWeighted(n)` because its zero value is useless, and panics on a negative n, which is API misuse.
- **upspin**
  - Top-level packages are nouns: `access`, `bind`, `dir`, `store`, `key`, `pack`. Implementations live under them, for example `store/{inprocess,remote,server}`.
  - Central interfaces such as `StoreServer` and `DirServer` live in package `upspin` ("global interfaces… for the components of the system"). These interfaces are the protocol and have many implementations, so they follow the "interface is the product" exception. They are not a counterexample to consumer-side interfaces.
  - It also has a `serverutil` package, a `…util` name used as part of a longer name.
- **tailscale**
  - No DI framework in `go.mod`. `tsd.System` is a hand-written registry of concrete subsystems, and only binaries import it.
  - `tsnet.Server` has no `New`. "Its exported fields may be changed until the first method call", and its zero defaults are documented.
  - It uses functional options only where options are rare, for example `ListenFunnel(..., opts ...FunnelOption)`.
- **FiloSottile/age**
  - The API is mostly functions: `Encrypt`, `Decrypt`, `Parse*`.
  - Two one-method interfaces, `Recipient` and `Identity`, are defined by the producer because they are the plugin point. Their doc comments state the error contract.
- **etcd-io/bbolt**
  - "Only a few types… DB, Bucket, Tx, and Cursor."
  - `Open(path, mode, *Options)`: nil options means defaults.
- **cockroachdb/pebble**
  - Long contractual doc comments, for example "It is always valid to pass a nil *Options".
  - `REQUIRES:` and `NB:` markers, and invariant comments on fields.
- **go-chi/chi**
  - Built on `http.Handler`, with middleware of the form `func(http.Handler) http.Handler`.
  - Its `chi.Context` holds routing state, stored inside the standard `context.Context`. It does not replace that context.
- **nats-io/nats-server**
  - A flat `package server`, with lock ordering documented in `locksordering.txt`.
  - Its files of 7,000–15,000 lines go against Google BP `#package-size`. Cite it for flatness and lock documentation, not for file size.
- **miekg/dns, hashicorp/raft**: protocol implementations. Not yet reviewed for this guide.
