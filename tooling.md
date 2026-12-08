# Tooling

A linter has no judgment. It can only notice some of the habits this guide describes and prompt you to look at the code again. When a flagged construct is deliberate, keep it and give the reason on the same line:

```go
//nolint:ireturn // picks an implementation at run time
```

## Required

- `gofmt`, or `goimports`, which is a superset of it (CRC `#gofmt`).
- `go vet ./...`.
- `go fix -diff ./...` in CI, which exits non-zero if the diff is not empty. Run `go fix ./...` locally to apply the fixes.
  - Since Go 1.26, `go fix` hosts the modernize analyzers and gates each fix on the file's Go version (`go help fix`).
  - Run `go tool fix help` to list them. In go1.26.5 that list does not include `errorsastype`, `atomictypes` or `bloop`.
  - Optional, for analyzers newer than your toolchain: `go run golang.org/x/tools/go/analysis/passes/modernize/cmd/modernize@latest -fix ./...`. pkg.go.dev describes it as "not an officially supported interface". It is still version-gated.
- `go test -race ./...`.

## Optional: golangci-lint

These linters catch some Java-shaped habits:

| Habit | Linter |
|---|---|
| Function returns an interface | `ireturn` (allow `error`, `empty`, `stdlib`, `generic`) |
| Large interface | `interfacebloat` (max 3, configurable) |
| `context.Context` in a struct | `containedctx` |
| `init()` | `gochecknoinits` |
| Mutable package variables | `gochecknoglobals` |
| `return nil, nil` | `nilnil` |
| `==` or a type assertion on errors | `errorlint`, with `errorf: false` because `%v` is a legitimate choice |
| Receiver names, `utils`-style package names, error flow, error strings | `revive` |
| DI containers, stream-helper libraries, mock generators | `depguard` |
| Modern APIs | `modernize`, in golangci-lint versions that include it |

No linter detects the larger shapes. These include:

- `GetX`/`SetX` pairs around a plain field.
- `FooService`/`fooServiceImpl` naming.
- Layered package layouts.
- Builders.
- DTO/mapper triples.
- Generic repositories.
- Interfaces extracted for mocking.
- Goroutines that nobody waits for.

Catching these is the job of the review questions in [README.md](README.md).
