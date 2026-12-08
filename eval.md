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

Each cell is one sample, so read these as direction, not measurement. Changes made in v2 because of this round:

- Interfaces in exported signatures (design.md).
- Limiting tasks versus limiting operations (concurrency.md).
- Cancellation surviving `%v` (errors.md).
- synctest with in-memory transports (testing.md).
- Bounded shutdown (README invariant 6).
- Test seams kept out of exported APIs, separate types at external boundaries, exact arithmetic (design.md).
- Timeouts, slog, `run()`, `Close` and `database/sql` (concurrency.md, errors.md).
