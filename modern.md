# Modern Go, by version

Use a feature only when the module's `go` directive (in `go.mod`) is at least the version in the "Since" column. `go fix` applies the same version gate.

Knowing that an API exists does not mean it is the better choice at a given spot. That part stays a judgment call ([design.md](design.md), "Loops versus helpers").

Versions below are checked against the release notes at `https://go.dev/doc/go1.NN` and pkg.go.dev.

## Language

| Since | Feature | Notes |
|---|---|---|
| 1.18 | `any`, generics | Prefer `any` in new code (Google decisions `#use-any`) |
| 1.21 | `min`, `max`, `clear` builtins | |
| 1.22 | Per-iteration loop variables | Applies to files whose module or build-tag version is ≥ 1.22. Copies like `v := v` are no longer needed |
| 1.22 | `for i := range n` | |
| 1.23 | Range-over-func iterators | See [design.md](design.md) for when to return `iter.Seq` |
| 1.24 | Generic type aliases | |
| 1.26 | `new(expr)` | Untyped constants take their default type: `new(30)` is `*int`. Write `new(30 * time.Second)` for a `*time.Duration` |
| 1.26 | Self-referential generic constraints | |
| 1.27 | Generic methods; promoted fields as keys in struct literals | |

## Standard library

| Since | API | Notes |
|---|---|---|
| 1.13 | `errors.Is`, `errors.As`, `%w` | |
| 1.18 | `strings.Cut`, `bytes.Cut` | |
| 1.20 | `strings.CutPrefix` and `CutSuffix`; `errors.Join`; `context.WithCancelCause` | |
| 1.21 | `slices`, `maps`, `cmp` (`Compare`, `Less`) | `slices.SortFunc` is **not stable**; use `SortStableFunc` when order of equal elements matters |
| 1.21 | `sync.OnceFunc`, `OnceValue`, `OnceValues` | |
| 1.21 | `context.WithoutCancel`, `AfterFunc`, `WithDeadlineCause`, `WithTimeoutCause` | |
| 1.22 | `cmp.Or` | Evaluates every argument. Wrong when a zero value such as `0` or `false` is a valid result |
| 1.22 | `slices.Concat` | |
| 1.22 | `net/http.ServeMux` method and wildcard patterns, `r.PathValue` | A `GET` pattern also matches HEAD. Use this before adding a router dependency (least mechanism) |
| 1.23 | `iter`; `slices.All/Values/Backward/Collect/Sorted/SortedFunc/Chunk`; `maps.All/Keys/Values/Insert/Collect` | **`maps.Keys` and `maps.Values` return `iter.Seq`, in unspecified order.** For a sorted slice use `slices.Sorted(maps.Keys(m))` |
| 1.23 | `unique` package; timers and tickers are collected without `Stop` | `time.Tick` is fine when you never stop it. Keep `NewTicker` when you need `Stop` or `Reset` |
| 1.24 | `strings.Lines`, `SplitSeq`, `FieldsSeq` (and the `bytes` equivalents) | |
| 1.24 | `T.Context`, `B.Context`, `B.Loop`, `T.Chdir` | |
| 1.24 | JSON `omitzero` tag | Uses `IsZero()` when present and omits a zero `time.Time`. Keep `omitempty` for empty strings, slices and maps |
| 1.24 | `os.Root` / `os.OpenRoot` | File access confined to a directory |
| 1.24 | `crypto/rand.Text`; `rand.Read` never fails | Use `crypto/rand` for keys and tokens, never `math/rand` (CRC `#crypto-rand`) |
| 1.24 | `runtime.AddCleanup`, `weak` | Prefer `AddCleanup` over `SetFinalizer` |
| 1.25 | `sync.WaitGroup.Go` | The function "must not panic" |
| 1.25 | `testing/synctest` generally available | |
| 1.25 | GOMAXPROCS respects container CPU limits | |
| 1.26 | `errors.AsType[E](err) (E, bool)` | |
| 1.26 | `slog.NewMultiHandler`, `bytes.Buffer.Peek`, iterators `reflect.Type.Fields/Methods` | |
| 1.26 | Crypto key generation ignores `random` | See [testing.md](testing.md) |
| 1.27 | `encoding/json/v2` generally available (it was an experiment behind `GOEXPERIMENT=jsonv2` in 1.25–1.26) | For new code only. Do not migrate existing v1 code without a test of the wire output |
| 1.27 | `uuid` package, `strings.CutLast` and `bytes.CutLast`, `URL.Clone` and `Values.Clone` | |

## JetBrains go-modern-guidelines

[JetBrains/go-modern-guidelines](https://github.com/JetBrains/go-modern-guidelines) is a useful list of which API exists in which version. Treat it as a checklist, not as authority.

- Its skill tells agents to follow it "even when nearby code … uses an older pattern". That is stronger than Google's local consistency, so we do not adopt it.
- We reject `maps_keys_values_iter`, which rewrites `range m` to `range maps.Keys(m)`. See [design.md](design.md).
- The following are judgment calls:
  - `fmt_appendf`: Go 1.27 removed this fixer "due to stylistic concerns".
  - `testing_b_loop`: it can change how nanosecond-scale benchmarks measure.
  - `atomic_types`: it changes struct layout.
  - `time_tick_gc`
  - `cmp_or`: see the caveat in the table above.
