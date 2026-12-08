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
