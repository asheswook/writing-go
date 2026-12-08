# Testing

A Go test is ordinary Go. It calls the function, compares the result and reports what went wrong. The translated version brings JUnit and Mockito with it: an assertion DSL, a generated mock for every collaborator, and interfaces pulled out of production types so that they can be mocked.

## Dependencies

**Default: use the real dependency. If that is impractical, use a small hand-written fake. Do not use generated mocks.** `[house]`, consistent with `[crc #interfaces]` and `[g #interfaces]`

This rule matters most because it reaches back into production code. Pulling an exported interface out of a type only so that a mock can be generated is the main way the interface-per-struct pattern gets into a Go codebase.

- Real dependencies are often cheap:
  - `httptest.NewServer`
  - `t.TempDir()`
  - `fstest.MapFS`
  - an in-memory or containerised database
  - a real SQLite file
- For outbound HTTP without a network, an `http.Client{Transport: roundTripFunc(...)}` exercises the real client code.
- If you need a fake, put it behind an interface that the **consumer** declares, and give it real, simple behaviour:

  ```go
  type fakeUsers map[string]*user.User

  func (f fakeUsers) User(_ context.Context, id string) (*user.User, error) {
  	u, ok := f[id]
  	if !ok {
  		return nil, user.ErrNotFound
  	}
  	return u, nil
  }
  ```

- Expectation DSLs such as `EXPECT().Times(1)` check which calls were made rather than what happened. They break on refactors that change nothing observable.

**The other choice is right** when the thing under test *is* the interaction. For example, "exactly one charge request is sent even under retries". Even then, a recording fake that counts calls usually reads better than a mock framework.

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
2. **Use an injected function field** (`now func() time.Time`), unexported and set by tests in the same package.
3. **Use `testing/synctest`** (generally available in Go ≥ 1.25) for code that sleeps, uses tickers or waits on timeouts. Inside a bubble, time advances only when every goroutine is durably blocked. **Real network I/O, including `httptest.NewServer`, does not count as durably blocked.** Inside a bubble, use an in-memory transport such as `http.Client{Transport: roundTripFunc}` or `net.Pipe`. Do not use a real listener there.
4. **Use a `Clock` interface** only when the code needs timers, tickers and `Now` together across package boundaries and synctest can't be used. tailscale's `tstime.Clock` is an example.

Avoid `time.Sleep` in tests to "wait for something to happen". Wait on a channel or condition, or use synctest. When the code under test does real I/O that synctest cannot host, such as a database file, separate the two: test the loop body directly by calling the function one tick would call, and test the scheduling with synctest and a fake body. To test what happens when a request is cancelled mid-operation, block inside the operation at a known point (a hook, a held lock, a test-only SQL function) and cancel there. Firing requests with random short timeouts and checking an invariant afterwards passes even if no request was ever cancelled at the interesting point. Run tests with `-race`, and use `-count=N` to look for flakiness.

- `t.Context()` (Go ≥ 1.24) is cancelled *before* `t.Cleanup` functions run, so don't use it inside a cleanup [doc: `testing`].
- For benchmarks, prefer `for b.Loop()` (Go ≥ 1.24) in new code. Benchmarks that size fixtures from `b.N` need restructuring before you convert them.
