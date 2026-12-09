# Evaluating this guide

A guide is worth what it changes in the code people and agents actually write. This file records how we test that and what the tests found. The test materials are in the `go-style-eval` workspace.

## Protocol

1. **Tasks.** Each task pulls hard toward the habits this guide targets, and every round uses tasks the guide has not been revised against:
   - a persisted service with an external provider
   - a background poller with limits and shutdown
   - a port of a Java/Spring service
   - a reusable library with an extension point
   - a CLI tool
2. **Conditions.** Each model writes the same tasks three times: with this guide, with a reference guide, and with no guide (control). The model, prompt and Go version stay fixed.
3. **Blind review.** A separate reviewer grades anonymised submissions without seeing the guides. It uses six axes: idiomatic shape, errors, concurrency, correctness, tests and simplicity. It also lists bugs and cross-submission patterns.
4. **Changing the guide.** A rule is added or changed only when one of these holds. Self-reported gaps from guided runs are leads to check, not evidence, because an agent asked for gaps always supplies some.
   - the pattern recurs across models or conditions,
   - a real bug traces back to the guide's wording or silence.

   A rule that changes nothing in the output is a candidate for deletion.
5. **Repeat** with fresh tasks, so the guide is not fitted to one task set.

## Results

### Round 1 (2026-12-08): guide v1, reference guide B, control

Models: Claude Sonnet 5.5 and GPT-6.2 Sol. Tasks: an orders service, a poller, and a Java notification-service port. Blind reviewer: Claude Opus 5.5. Scores are out of 90.

| Model | v1 | B | none |
|---|---|---|---|
| Sol | 83 | 79 | 73 |
| Sonnet | 77 | 71 | 61 |

Each cell is one sample, so read these as direction, not measurement.

**Changes caused by defects in guided output**, meaning the guide's wording or its silence produced the problem:
- Interfaces in exported signatures. v1's "unexported is the norm" led two guided runs to put unexported types in exported constructors.
- Limiting tasks versus operations. v1 suggested `errgroup.SetLimit` where it does not fit.
- Cancellation surviving `%v`. Two guided runs followed v1's "use `%v` at storage boundaries" and lost `context.Canceled`.
- synctest with in-memory transports.

**Added from self-reported gaps (unverified):** timeouts, slog, `run()`, `Close`/`database/sql`. All six runs, including the controls, already did these well. By rule 4 they are candidates for deletion if round 2 shows no effect.

### Rules for later rounds
- Include an arm with the previous guide version, so a change is measured against what it replaced.
- Run at least two samples per cell.
- Keep the raw blind-review output in the workspace.
- Word budget: the guide must not grow between rounds without a measured defect to justify it. Agents asked for gaps will always report some.

### Round 2 (2026-12-09): guide v2.1/v2.2, v1, reference guide B, control

Models: Sonnet 5.5 and GPT-6.2 Sol, with 2 samples per cell. Tasks: a generic cache library, a streaming CLI, and a port of the Spring inventory service. There were two independent blind graders, Opus 5.5 and Fable 5.2, and their raw output is kept in `go-style-eval/review2-*.md`. The table shows mean scores out of 90 as Opus / Fable / average.

| Model | v2 | v1 | B | none |
|---|---|---|---|---|
| Sol | 80.5 / 80.5 / **80.5** | 74.5 / 77.5 / 76.0 | 72.5 / 75.0 / 73.8 | 64.5 / 72.5 / 68.5 |
| Sonnet | 82.0 / 75.0 / **78.5** | 81.5 / 75.0 / 78.2 | 81.0 / 74.0 / 77.5 | 74.5 / 69.5 / 72.0 |

- Both graders put v2 first or tied-first for both models. For Sol, v2 is ahead of v1 by 4.5 points, and both Sol v2 samples took ranks 1–2 under Fable. For Sonnet, v2, v1 and B are within one point of each other, which is noise.
- Defects are counted by Fable, at the site level:
  - **Java shape** (single-implementation interfaces, layers, exported test hooks): 18 in Sonnet with no guide and 2 in Sonnet with B. Both v1 and v2 had 0.
  - **Lost cancellation:** 11 sites in one Sol v1 run and 19 in one Sol B run; 0 in both Sol controls and both Sol v2 runs. The honest reading is that v1's and B's wording induced it and v2 removed it.
  - **Bounded shutdown (u3):** unbounded in Sonnet v1 2/2, B 2/2, none 1/2, v2 0/2.
  - **Doc comments:** 14–17 missing exported docs per Sol run under none and B; 0 under v1 and v2.
  - **Unchecked errors** (shipped config, errcheck, Sonnet): none 45, B 25, v1 8, v2 5.
  - **Unexported interfaces in exported signatures:** no run in any arm had the defect in round 2; the round-1 finding did not replicate. Kept because `iface` enforces it at no cost.
  - **Sleep-based tests:** 11–13 in every Sonnet arm, and the guides made no difference here. This was the main gap left in v2.
- Effects of the v1→v2 additions that came from self-reported gaps: every run in both rounds, controls included, already set `ReadHeaderTimeout`, `MaxBytesReader` and `NotifyContext`, checked `rows.Err`, and used a `run` function. **These sections had no measurable effect.** In v2.3 they were cut to one or two lines each.

Changes in v2.3, from defects that recurred across runs or that both graders judged general:
- `singleflight` limits (a factual correction; it did not change output: all 16 runs hand-wrote per-key flights).
- Invariant 9 now exempts a `Run` loop that returns nil when it is asked to stop. This removes a contradiction with the `serve` example.
- Invariant 1 now exempts diagnostic writes.
- Separating scheduling from real network I/O in tests, and deterministic mid-operation cancellation tests. A hypothesis aimed at the sleep-based tests, which no guide has moved so far; to be deleted if round 3 shows no effect.
- Parse flags before config, so that `--help` does not depend on the config file (3 runs had this bug).
- Constructor options return errors rather than panicking.
- Plug-in interfaces ask only for the mechanism (one sentence).
- Cuts: tool-enforced convention rows, timeouts, `database/sql` details, the singleflight solution sentence. Guidance excluding `sources.md` and `eval.md` shrank.

## v3 rewrite

### Trigger (2026-12-09)

Not a measured round. The user read a real codebase written under v2.4 (knowledge-tree) and judged it "not pretty Go: hexagonal, Java-like". The evidence, checked in the code:

- `growth`, `retrieval`, `worker` and `server` each declare their own `Store` and `Embedder` interfaces. Three `Embedder`s are identical.
- `worker.Store` embeds `growth.Store` and `retrieval.Store` and adds 4 methods; `worker.QueueStore` embeds that and adds 3 more; `server.Store` has 8 methods. Four interfaces carry `//nolint:interfacebloat`, one of them the shared store contract in `storetest`.
- 17 of 24 store methods take `workspace string` as their first argument after ctx.
- The domain package `tree` holds `JSONColumn`, `TextColumn`, `PlanWrite` and `StoreVector`, and 77 exported struct types, including per-call `XRequest`/`XResult` pairs (`ApplyRequest`/`ApplyResult`, `SearchRequest`/`SearchResult`, `VectorsRequest`/`VectorsResult`, …).
- `growth.Input` and `retrieval.Input` are command objects carrying the store, the embedder, the model and the arguments.
- `Supervisor` and `Worker` hold their dependencies as exported fields and are wired in `main`.

None of this broke a v2.4 rule. Most of it followed one: each port was a "small interface declared by the consumer", exported "because it appears in an exported signature", with a fake "behind an interface the consumer declares". Round 1 and 2 graders did not flag it. A likely reason, not verified: their tasks were small enough that one or two consumer interfaces looked reasonable, and the shape only shows across several packages sharing one store.

### Audit of v2.4 rules for their effect on code shape

| v2.4 rule | Effect on the code it produces | v3 decision |
|---|---|---|
| design.md "Deciding who owns the interface" 4-step procedure, consumer declares | Every package that uses a store declares a port with the methods it calls; read as a procedure, it applies to every dependency | **Cut.** Replaced by "declare an interface when different types are used interchangeably today", with "this package depends on that package" listed as not a reason |
| Step 3: export the interface once it appears in an exported signature | Ports become exported API (`growth.Store`) | **Cut.** Depend on the concrete type; `iface` switched from `unexported` to `unused`, `identical`, `opaque` |
| Step 1: a test fake counts when the real dependency is impractical | Leaves "impractical" to judgment, so any dependency can justify a port plus fake | **Reworded** in testing.md: real store in `t.TempDir()`, `httptest` at the wire; one interface only for a system that cannot run |
| testing.md "put the fake behind an interface the consumer declares" (with `fakeUsers` example) | The canonical example of a port | **Cut** example and rule |
| "Size: one or two methods common" as a side note | Size never constrained anything; `interfacebloat` at 5 was `nolint`ed | **Promoted** to the central idea (EG + proverb); >3 methods is a warning sign; `interfacebloat` max 3 |
| "Interfaces only for mocking" | Correct, but stated as a prohibition next to a procedure that produced the same thing | **Kept**, folded into "not reasons" |
| "Test seams stay out of exported API"; "unexported field that tests set" as option 2 | Pushed toward `newID func() string`, `now func() time.Time` fields, i.e. injection in miniature | **Reworded**: arguments, synctest, real dependencies first; unexported func field last |
| testing.md time ladder: injected `now` field as step 2 | Same | **Reordered**: synctest before a func field |
| "Wiring is passing arguments in main" + `user.Open(db)` / `user.Handler(users)` example | Read as constructor injection; objects that take objects | **Reworded**: wiring is a few direct calls; a long `main` means the objects are wrong, not that a container is missing |
| "Make the zero value useful" + exported fields | Applied as `Worker{Store:…, Embedder:…}` exported dependency fields with a panicking zero value | **Reworded**: zero value is about data and state; required dependencies are parameters |
| "Export plain data" | Fine for data, but compounded the above | **Kept**, shortened |
| Invariant 4 ctx-first, ctx for I/O | Neutral; ctx is not the cause of `workspace string` repetition | **Kept** |
| "One type per concept", separate type at external boundaries | Agents treated every package boundary as "external" and made request/result pairs | **Reworded**: an in-process call is not an external contract; added parameters-in/results-out and the command-object rule |
| (silence) on handle types | Nothing stopped id-first APIs | **Added**: model the thing as a type with methods (bbolt, database/sql) |
| (silence) on domain packages holding storage helpers | Nothing stopped `tree.JSONColumn` | **Added** |
| errors.md "three kinds are enough" table | Presents sentinels and types as peers of opaque errors; risk of a per-package error vocabulary nobody checks (not observed as a defect in knowledge-tree) | **Reworded**: opaque is the default; sentinel or type only when a caller branches today |
| concurrency.md three worker shapes with a `Poller` type | Read as "make a type per long-running thing" (`Supervisor`, `Worker`) | **Reworded**: shapes of a call, plain function first; example is now a function |
| "Exported API is a promise" | Encouraged API ceremony (exported interfaces, option structs) inside `internal/` | **Reworded**: inside `internal/` the promise is only to your module |
| README "keep interfaces small and let the caller own them" | The ownership half drove ports | **Replaced** by "interfaces describe behaviour, smaller is better, standard ones first; depend on concrete types" |
| principles.md Java-constraint table | Said "a consumer declares the interface later", which is ports again | **Reworded**; added rows for ports and for methods on non-struct types |
| conventions.md role-suffix list | Missed `Service`, `Repository`, `Port`, `Adapter`, `Input` | **Extended** |
| Invariants 1–10, errors.md wrapping/cancellation, concurrency lifetimes and bounded shutdown, testing synctest and deterministic cancellation | Supported by round 1–2 evidence; no ceremony effect | **Kept** unchanged |

### What v3 adds

- design.md "Types and methods", "Interfaces" (EG's chapter: behaviour, size, standard interfaces, one type many interfaces, methods on any named type, `HandlerFunc`, conversions, embedding, optional-interface upgrades, `#generality` reconciled with CRC), "Dependencies", "Data".
- shapes.md: seven before/after pairs.
- concurrency.md: EG channel idioms (semaphore, reply channels, fan-out, leaky buffer).
- conventions.md: receivers, `if` with init, `defer`, print verbs.
- `[prov]` tag for Go Proverbs.
- golangci.yml: `interfacebloat` max 3; `iface` analyzers `unused`, `identical`, `opaque`. Verified with golangci-lint v2.15.0 `config verify`.

Validation: every `[eg]`, `[crc]`, `[g]`, `[bp]`, `[tc]` anchor was checked against the live pages' `id` attributes on 2026-12-09; the design.md and shapes.md Go examples (handle chains on bbolt and database/sql, `ByteSlice`, `Sequence`, `HandlerFunc`, `Counter`, the `io.Copy` upgrade, enum `String`, `run`, the notes packages, channel idioms, `serve`) compile and pass `go vet` in a scratch module with Go 1.26.

**v3 is unmeasured.** It is a response to one reader's review of one codebase, not to a blind round. Round 3 should include a multi-package task (at least three packages sharing a store and one external client) so that per-package ports can appear, an arm with v2.4, and a count of: interfaces per implementation, methods per interface, id-first parameters, and `Input`/`Request` types for in-process calls. If v3 does not reduce these against v2.4, its additions are candidates for deletion like any other rule.
