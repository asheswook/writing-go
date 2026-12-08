# Tooling

A linter has no judgment. What it can do is catch some of the habits this guide describes and ask for a second look. When a flagged construct is deliberate, keep it and give the reason on the same line:

```go
//nolint:ireturn // picks an implementation at run time
```

A codebase with a handful of reasoned `nolint` comments is in good shape. One that adds them only to silence the tool is telling you the tripwire is in the wrong place. Change the configuration instead.

## Baseline (every project)

- `gofmt`/`goimports`.
- `go vet ./...`.
- `go test -race ./...`.
- `govulncheck ./...`.
- **golangci-lint** with the `standard` set: `errcheck`, `govet`, `ineffassign`, `staticcheck`, `unused`. These linters find real bugs, and nearly every project the guide cites as an exemplar (bbolt, nats-server, raft) enables them or a superset.

## `go fix` policy

Since Go 1.26, `go fix` hosts the modernize analyzers. Each fix is gated on the file's Go version [doc: `golang.org/x/tools/go/analysis/passes/modernize`]. Run `go tool fix help` to list the analyzers.

- Locally, run `go fix -diff ./...` and **review** the diff. Apply what reads better and leave the rest.
- To gate on it in CI, use explicit flags. A flag selects or excludes a single analyzer. For example, `go fix -diff -fmtappendf=false ./...` runs every analyzer except `fmtappendf`. Go 1.27 removed that one "due to stylistic concerns". Decide per project which analyzers are judgment calls and turn them off; `slicescontains` and `mapsloop` are candidates. CI fails on a non-empty diff from the rest.
- The analyzer set changes between toolchain releases, so pin the toolchain in CI.

## Optional tripwires

[golangci.yml](golangci.yml) adds linters that catch some Java-shaped habits. It was checked against golangci-lint v2.15.0.

| Habit | Linter | Notes |
|---|---|---|
| A function returns an interface | `ireturn` | Allows `anon`, `error`, `empty`, `stdlib`, `generic` |
| A large interface | `interfacebloat` | `max: 5`. The stdlib has `context.Context` (4) and `net.Conn` (8) |
| `context.Context` stored in a struct | `containedctx` | |
| `init()` | `gochecknoinits` | |
| `==` or a type assertion on an error | `errorlint` | Set `errorf: false`: `%v` is a legitimate choice. It does not flag documented exceptions such as `io.EOF` from `Read` |
| Receiver names, package names, error strings, error flow, ctx position | `revive` | `package-naming` catches `utils` in revive ≥ 1.15 |
| DI containers, stream helpers, mock generators | `depguard` | Lists are per project |

We do not enable `gochecknoglobals`. It flags every package-level variable except a few patterns, including immutable lookup tables and shared HTTP clients, so it produces more noise than signal.

## What no linter catches

These habits get past every linter above:

- `GetX`/`SetX` pairs around a plain field
- `FooService`/`fooServiceImpl` naming
- layer-named packages other than the blocklisted words
- an interface declared next to its only implementation
- builders
- DTO/mapper triples
- generic repositories
- interfaces extracted for mocking
- goroutines nobody waits for
- a `Start()` with no `Close`
- unbounded shutdown

Most of this guide is about these habits. They are caught by an author who understands the direction and by a reviewer reading the diff with the questions in [README.md](README.md).
