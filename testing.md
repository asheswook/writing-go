# Testing

A Go test is ordinary Go. It calls the function, compares the result and reports what went wrong. The translated version brings JUnit and Mockito with it: an assertion DSL, a generated mock for every collaborator, and interfaces pulled out of production types so that they can be mocked.

## Dependencies

**Default: test against the real dependency. Fake only what you cannot run, and fake it at the wire, not behind a new interface.** `[house]`, following `[crc #interfaces]` ("design the API so that it can be tested using the public API of the real implementation") and `[bp #use-real-transports]`

Interfaces declared so that tests can substitute a fake are the main way ports and adapters get into Go code ([shapes.md](shapes.md#ports-per-package)).

- Your own storage: a real SQLite file or bbolt DB in `t.TempDir()`, or a containerised Postgres. A shared helper that opens a fresh store per test is the whole test fixture.
- Files: `t.TempDir()`, `fstest.MapFS` (anything taking an `fs.FS`).
- A remote HTTP API: `httptest.NewServer` with a handler that answers like the service, passed as the client's base URL. Or `http.Client{Transport: roundTripFunc(...)}` when no listener is wanted. Both exercise the real client code.
- A standard interface already in the signature (`io.Reader`, `http.Handler`, `fs.FS`): pass a `strings.Reader`, a `HandlerFunc`, a `MapFS`.
- When a function takes a function value (`now func() time.Time`), pass a closure.

When the real thing cannot run locally, or is too slow to run in every test, a hand-written in-memory implementation with real, simple behaviour is fine (raft's `InmemStore`). It implements the interface that already exists (the shared one of [design.md](design.md#dependencies), or one small one for a remote system), not a new one per package, and the same contract tests run against it and the real implementation.

- Do not use generated mocks or expectation DSLs (`EXPECT().Times(1)`). They check which calls were made rather than what happened, and break on refactors that change nothing observable.

**The other choice is right** when the thing under test *is* the interaction: "exactly one charge request is sent even under retries". An `httptest` handler that counts requests usually says this best.

## Assertions and comparison

**Default: use plain `testing`, with `go-cmp` for structured values.**

```go
got, err := Parse(in)
if err != nil {
	t.Fatalf("Parse(%q): %v", in, err)
}
if diff := cmp.Diff(want, got); diff != "" {
	t.Errorf("Parse(%q) mismatch (-want +got):\n%s", in, diff)
}
```

- Avoid assertion libraries `[tc #assert-libraries]`. Google bans them in its codebase `[g #assertion-libraries]`. **The other choice is right** when a repository already uses testify consistently. Consistency within the repository matters more than this preference.
- Use `==` for comparable values. For structured values, prefer `cmp.Diff`/`cmp.Equal` (`github.com/google/go-cmp`, test-only) over `reflect.DeepEqual`, which "is sensitive to changes in unexported fields" `[tc #equality-comparison-and-diffs]`. Older code, including much of the standard library, uses `DeepEqual`. Don't rewrite it as part of unrelated changes.
- Failure messages read `Func(input) = got, want want`, with got before want. Label diffs `(-want +got)` `[tc #got-before-want]` `[tc #print-diffs]`.
- Report a mismatch with `t.Error` and keep going. Use `t.Fatal` when setup fails or continuing makes no sense `[tc #keep-going]`. **Invariant 7:** `FailNow` (and so `Fatal`) "must be called from the goroutine running the test" `[doc: testing]` `[bp #dont-call-tfatal-from-separate-goroutines]`.
- Helpers take `t testing.TB` and call `t.Helper()` `[tc #mark-test-helpers]`.
- Don't compare serialized bytes when the encoder doesn't promise stable output. Parse the result and compare semantically `[tc #compare-stable-results]`.

## Structure

- **Tables** fit when many cases run the same steps on different data. When some cases need different checking logic, write separate test functions, or two tables, one for success and one for errors `[tc #table-driven-tests-vs-multiple-test-functions]`. A table whose rows carry setup functions, check functions and mode flags has turned into several tests sharing a loop.
- Give subtests names that are still readable after escaping `[tc #choose-human-readable-subtest-names]`.
- New packages should have a runnable `Example`, or a test showing a complete call sequence `[crc #examples]`. This applies to packages others import. `internal/` packages behind a binary may skip it.
- Golden files go under `testdata/`, which the go tool ignores. An `-update` flag is a convention that each test defines itself.

## Time and determinism

`[house]`, combining `[doc: testing/synctest]` with exemplar practice. Go down this list and stop at the first option that works:

1. **Pass the time as an argument**: `limiter.Allow(id, now)`. This is the simplest and fully deterministic.
2. **Use an unexported function field** (`now func() time.Time`) set by tests in the same package.
3. **Use `testing/synctest`** (Go ≥ 1.25) for code that sleeps, uses tickers or waits on timeouts. Time advances only when every goroutine in the bubble is durably blocked. **Real network I/O, including `httptest.NewServer`, is not durably blocked**; inside a bubble use `http.Client{Transport: roundTripFunc}` or `net.Pipe`.
4. **A `Clock` interface** only for timers, tickers and `Now` together across packages where synctest can't be used (tailscale's `tstime.Clock`).

Avoid `time.Sleep` in tests to "wait for something to happen". Wait on a channel or condition, or use synctest. synctest works with local file I/O, including a pure-Go SQLite driver. When the code needs a real listener or network connection, which synctest cannot host, separate the two: test the loop body by calling it directly, and test the scheduling with synctest and a fake body. To test cancellation mid-operation, block inside the operation at a known point (a held lock, an `httptest` handler that waits on a channel) and cancel there. Random short timeouts followed by an invariant check pass even if nothing was ever cancelled at the interesting point. Run tests with `-race`, and use `-count=N` to look for flakiness.

- `t.Context()` (Go ≥ 1.24) is cancelled *before* `t.Cleanup` functions run, so don't use it inside a cleanup [doc: `testing`].
- For benchmarks, prefer `for b.Loop()` (Go ≥ 1.24) in new code. Benchmarks that size fixtures from `b.N` need restructuring before you convert them.
