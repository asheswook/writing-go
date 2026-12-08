# Modern Go, by version

Use a feature only when the module's `go` directive (in `go.mod`) is at least the version in the "Since" column. `go fix` applies the same gate per file.

The tables say which API exists. Whether to use it at a given spot is a separate judgment, covered in [design.md](design.md#generics-iterators-and-loops).

Checked on 2026-12-08 against `api/go1.N.txt` in the Go source tree and the release notes at `go.dev/doc/go1.N`.

## Language

| Since | Feature | Notes |
|---|---|---|
| 1.18 | `any`, generics | |
| 1.21 | `min`, `max`, `clear` | |
| 1.22 | Per-iteration loop variables; `for i := range n` | Loop variables are per-iteration for files whose module (or build tag) is ≥ 1.22. `v := v` copies are then unnecessary |
| 1.23 | Range-over-func iterators | |
| 1.24 | Generic type aliases | |
| 1.26 | `new(expr)`; self-referential generic constraints | `new(30)` is `*int`. Write `new(30 * time.Second)` for `*time.Duration` |
| 1.27 | Generic methods; promoted fields as keys in struct literals | |

## Standard library

| Since | API | Notes |
|---|---|---|
| 1.13 | `errors.Is`, `errors.As`, `%w` | |
| 1.18 | `strings.Cut`, `bytes.Cut` | |
| 1.20 | `strings.CutPrefix`/`CutSuffix`; `errors.Join`, multiple `%w`; `context.WithCancelCause` | |
| 1.21 | `slices`, `maps`, `cmp`; `sync.OnceFunc`/`OnceValue`/`OnceValues`; `context.WithoutCancel`/`AfterFunc`/`WithDeadlineCause`/`WithTimeoutCause`; `log/slog` | `slices.SortFunc` is **not stable**. Use `SortStableFunc` when the order of equal elements matters |
| 1.22 | `cmp.Or`; `slices.Concat`; `ServeMux` method and wildcard patterns, `r.PathValue` | `cmp.Or` evaluates every argument, and is wrong when a zero value (`0`, `false`) is a valid result. A `GET` pattern also matches HEAD. Try `ServeMux` before adding a router |
| 1.23 | `iter`; `slices.All/Values/Backward/Collect/Sorted/SortedFunc/Chunk`; `maps.All/Keys/Values/Insert/Collect`; `unique` | **`maps.Keys` and `maps.Values` return `iter.Seq` with unspecified order.** For a sorted slice, use `slices.Sorted(maps.Keys(m))`. Timers and tickers are collected without `Stop` |
| 1.24 | `strings.Lines`/`SplitSeq`/`FieldsSeq` (and `bytes` equivalents); `T.Context`, `B.Loop`, `T.Chdir`; JSON `omitzero`; `os.Root`; `crypto/rand.Text`; `runtime.AddCleanup`, `weak` | `omitzero` calls `IsZero()` when the type has one, and omits a zero `time.Time`. Prefer `AddCleanup` over `SetFinalizer` |
| 1.25 | `sync.WaitGroup.Go`; `testing/synctest` GA; container-aware GOMAXPROCS | The function passed to `wg.Go` must not panic |
| 1.26 | `errors.AsType[E]`; `slog.NewMultiHandler`; `bytes.Buffer.Peek`; `go fix` hosts the modernizers | Crypto key generation ignores its `random` argument. For deterministic tests use `testing/cryptotest.SetGlobalRandom` |
| 1.27 | `encoding/json/v2` GA (it was experimental in 1.25–1.26); `uuid`; `strings`/`bytes.CutLast`; `URL.Clone`; goroutine leak profile | Release notes: "users are not required to migrate". `[house]`: prefer it in new code; don't migrate v1 code without a test of the wire output |

## Using modernizer lists

[JetBrains go-modern-guidelines] and the `modernize` analyzers are good at telling you **what exists**. They do not decide what reads better at a given spot. Two of their suggestions we do not follow:

- **Rewriting `range m` to `range maps.Keys(m)`.** See [design.md](design.md#generics-iterators-and-loops).
- **Overriding local consistency.** The JetBrains skill says to follow its suggestions even when nearby code uses an older pattern. We do not.

[JetBrains go-modern-guidelines]: https://github.com/JetBrains/go-modern-guidelines
