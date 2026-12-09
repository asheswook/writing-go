# Tooling

A linter has no judgment. What it can do is catch some of the habits this guide describes and ask for a second look. When a flagged construct is deliberate, keep it and give the reason on the same line:

```go
//nolint:ireturn // picks an implementation at run time
```

A handful of reasoned `nolint` comments is healthy. Many unreasoned ones mean the tripwire is in the wrong place; change the configuration.

## Baseline (every project)

- `gofmt`/`goimports`.
- `go vet ./...`.
- `go test -race ./...`.
- `govulncheck ./...`.
- **golangci-lint** with the `standard` set (`errcheck`, `govet`, `ineffassign`, `staticcheck`, `unused`) and the `std-error-handling` exclusion preset. The preset silences `errcheck` on every `Close`, `Flush` and print call, write paths included, so a checked write-path `Close` has to be enforced in review. These linters find real bugs. Among the exemplars, bbolt enables all of them; nats-server and raft enable subsets.

## `go fix` policy

Since Go 1.26, `go fix` hosts the modernize analyzers. Each fix is gated on the file's Go version (see [go.dev/blog/gofix](https://go.dev/blog/gofix)): with `go 1.20` in `go.mod`, the `slices.Contains` fix is not offered. Run `go tool fix help` to list the analyzers.

- Locally, run `go fix -diff ./...` and **review** the diff. Apply what reads better and leave the rest.
- To gate on it in CI, use explicit flags. A flag selects or excludes a single analyzer. For example, `go fix -diff -fmtappendf=false ./...` runs every analyzer except `fmtappendf`. Go 1.27 removed that one "due to stylistic concerns". Decide per project which analyzers are judgment calls and turn them off; `slicescontains` and `mapsloop` are candidates. CI fails on a non-empty diff from the rest.
- The analyzer set changes between toolchain releases, so pin the toolchain in CI.

## Optional tripwires

[golangci.yml](golangci.yml) adds linters that catch some Java-shaped habits. It was checked against golangci-lint v2.15.0 (v3, 2026-12-09): `config verify` passes, the guide's compiled examples produce no findings, and a ports-shaped sample triggers `interfacebloat`, `iface` (`identical`, `opaque`) and `unused`.

| Habit | Linter | Notes |
|---|---|---|
| A function returns an interface | `ireturn` | Allows `anon`, `error`, `empty`, `stdlib`, `generic` |
| A large interface | `interfacebloat` | `max: 3`. The stdlib has `context.Context` (4) and `net.Conn` (8); protocols with many implementations earn a `nolint` with that reason. A port that mirrors one store does not |
| `context.Context` stored in a struct | `containedctx` | |
| `init()` | `gochecknoinits` | |
| `==` or a type assertion on an error | `errorlint` | Set `errorf: false`: `%v` is a legitimate choice. Exempts only allow-listed stdlib calls; `== io.EOF` after a call it does not know about is flagged, so use `errors.Is` there or justify inline |
| Receiver names, package names, error strings, error flow, ctx position | `revive` | `package-naming` with `check-extra-bad-name` catches `util(s)`, `common`, `misc`, `types`, `interfaces`, `api`, `helpers`, `models` |
| Interfaces nothing in the package uses, the same method list declared twice, a constructor returning an interface with one implementation | `iface` (`unused`, `identical`, `opaque`) | Per-package scope: it cannot see the same port declared in several packages; review catches that |
| DI containers, stream helpers, mock generators | `depguard` | Lists are per project |

We do not enable `gochecknoglobals`: it flags immutable tables and shared clients too, more noise than signal.

## What no linter catches

Most of what this guide is about: the shapes in [shapes.md](shapes.md) (per-package ports, composite ports, identifier-first APIs, command objects, plumbing in domain packages, forwarding service structs), layered packages, builders, DTO/mapper triples, generic repositories, getter/setter pairs, goroutines nobody waits for, unbounded shutdown, and unchecked write-path `Close` (the preset hides it). A `//nolint:interfacebloat` on an interface with one implementation is worth a search. Review with the questions in [README.md](README.md).
