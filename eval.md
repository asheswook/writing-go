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
4. **Changing the guide.** A rule is added or changed only when one of these holds:
   - the pattern recurs across models or conditions,
   - at least two guided runs report the same gap,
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
