# Errors

Go treats failure as an ordinary value that the caller inspects. Most of what makes error handling feel foreign in translated code comes from trying to get exceptions back.

## Handling

- **Invariant 1: handle, return, or justify.** "Do not discard errors using _ variables" `[crc #handle-errors]`. In the rare case where ignoring an error is right, add a comment that explains why it is safe `[g #handle-errors]`. The cleanup calls in [Cleanup and Close](#cleanup-and-close) are the standing exception.
- **Errors go last, out of band.** Don't signal failure with `-1`, `""` or `nil`. Return an `error`, or a `bool` when no explanation is needed `[crc #in-band-errors]`.
- **Keep the happy path at the left margin.** Return early on errors. Don't write `else` after a branch that returns `[crc #indent-error-flow]` `[eg #if]`.
- **Keep failure visible** `[house]`. Helpers that hide `if err != nil` make code shorter and failure paths harder to see. That includes `Try(func)`, `Result[T]` and `Must` wrappers around ordinary fallible calls. **The other choice is right** for `Must` on input known to be valid at program start, such as `regexp.MustCompile` on a constant `[g #must-functions]`, and in tests and `main` packages. tailscale's `util/must` is used almost entirely there.

## Wrapping

Use this procedure whenever you pass an error upward `[bp #adding-information-to-errors]`:

1. **Is there anything to add?** If the only thing you would say is "it failed", `return err`.
2. **Add what this function was doing**, in lower case: `fmt.Errorf("load config: %w", err)`. Don't repeat what the inner error already says; `os` errors already include the path, for example. Prefer leaving out stop words such as "failed to", "couldn't" and "unable to", because they stack up into `failed to X: failed to Y: …`. This is a default. Some well-written code uses them.
3. **Choose `%w` or `%v`:**
   - **`%w`** when callers should be able to inspect the cause with `errors.Is` or `errors.As`. The cause then becomes part of your API, so document it and test it.
   - **`%v`** when the cause is an implementation detail whose text helps but whose identity you don't want to commit to. This applies especially at system boundaries (RPC, IPC, storage), where you translate domain errors into your own canonical set.
      - **Exception:** cancellation must remain visible (Invariant 9). Even when you use `%v` for a driver error, if the operation stopped because the caller's context ended, return an error that satisfies `errors.Is(err, ctx.Err())`. For example, check `if ctx.Err() != nil { return fmt.Errorf("save order: %w", ctx.Err()) }` before translating.
4. **Placement:** put `%w` at the end (`"...: %w"`). A sentinel may go first: `fmt.Errorf("%w: bad header %q", ErrParse, h)` `[bp #placement-of-w-in-errors]`.

**Who adds which prefix** `[house]`. A package that crosses a boundary, such as a storage or client package, may name itself as the origin (`sqlite: ...`) `[eg #errors]`. Each caller above it adds only the operation it was performing. If a prefix repeats in a chain, one layer is redundant and should drop it.

Error strings start with a lower-case letter, unless the first word is a proper noun, an acronym or an exported name, and they have no trailing punctuation `[crc #error-strings]` `[g #error-strings]`.

## Kinds of error

**Default: three kinds are enough.** `[house]`, reflecting stdlib practice

| Kind | Use it when | Example |
|---|---|---|
| Opaque | Callers only need to know that it failed | `fmt.Errorf("parse %s: %v", name, err)` |
| Sentinel | Callers branch on the condition | `var ErrNotFound = errors.New("user: not found")` |
| Type | Callers need data from the error | `type ParseError struct{ Line int; Err error }` |

- **Type versus sentinel.** If a caller would need to read a field (which placeholder, which line, which channels failed), use a type. If a caller would only ask "was it this?", use a sentinel.
- **Several causes.** A domain error that wraps several failures can implement `Unwrap() []error` so that `errors.Is` and `errors.As` see each one (Go ≥ 1.20). `errors.Join` covers the simple case when the causes have no other data.
- **Don't build exception hierarchies.** For example, `AppError` ← `NotFoundError` ← `UserNotFoundError`, each carrying an HTTP status, plus an "is any error from this package" umbrella. A hierarchy like that mixes two questions. *What went wrong* belongs to the package that produced the error. *How to present it* belongs to the edge that reports it, usually one `switch` that maps `user.ErrNotFound` to 404. `err != nil` already answers "is any error".

**When the other choice is right.** A package whose callers really do need a machine-readable code (an RPC status, a SQLSTATE, an operation kind) should have one error type that carries it. upspin's `errors.Error{Kind, Op, …}`, used across the codebase, is a deliberate design of this kind.

**Invariant 2: exported functions return `error`**, not a concrete error type. A typed nil pointer stored in an interface is not `== nil` `[g #returning-errors]`.

## Inspecting

- **Use `errors.Is`** for sentinels, and **`errors.As`** or **`errors.AsType[T]`** (Go ≥ 1.26) for types, because wrapping breaks `==` and type assertions `[doc: errors]`.
- **The exception is a producer that documents an unwrapped sentinel.** `io.Reader` "must return EOF itself, not an error wrapping EOF, because callers will test for EOF using ==" `[doc: io]`. Using `==` is correct there, and it is what the standard library does. Elsewhere, for example `sql.ErrNoRows` (unwrapped in practice, but not promised), use `errors.Is`.
- Don't compare error strings in code or in tests. Test the semantics with `errors.Is` or `errors.As`. Checking that a message *contains* something, such as a parameter name, is fine `[tc #test-error-semantics]`.

## Cleanup and Close

`[house]`, following the stdlib (`os.WriteFile`) and the `std-error-handling` exclusions in golangci-lint.

- **Read paths:** `defer f.Close()` with the error ignored is fine. Nothing that was read depends on the close succeeding.
- **Write paths:** the `Close` error can mean data was lost, so check it. The stdlib pattern from `os.WriteFile`:

  ```go
  _, err = f.Write(data)
  if err1 := f.Close(); err1 != nil && err == nil {
  	err = err1
  }
  return err
  ```

  In a function with a named result, a deferred closure that sets `err` when it is nil does the same job. Naming a result so that a deferred closure can change it "is always OK" `[crc #named-result-parameters]`.
- **`database/sql`:** close `Rows` and check `rows.Err()` after the loop `[doc: database/sql]`. With a transaction, `defer tx.Rollback()` is safe after `Commit`, and its error can be ignored.
- **HTTP response bodies** are always closed. Read or discard the body if you want the connection reused.

## Reporting and logging

- **Report each error once** `[bp #logging-errors]`. "If you return an error, it's usually better not to log it yourself." Log at the edge that decides what happens next: the HTTP handler, the loop in `main`, a background worker with nobody to return to. Logging and also returning an error puts the same failure in the log at every level it passes through.
- **Loggers** `[house]`. Libraries return errors. A library that must log, such as a long-running worker, takes a `*slog.Logger` as a field or argument, and a nil field means discard. It does not reach for a global logger. Applications choose the handler in `main`.

## Panic

"Don't use panic for normal error handling" `[crc #dont-panic]`. `panic` is right in these cases:

- **API misuse or an impossible state**, the kind a caller could only cause through a bug. `semaphore.NewWeighted` panics on a negative size, and the reflect package panics on misuse `[bp #when-to-panic]`.
- **A program that cannot start.** Failing during initialisation is fine `[eg #panic]`.
- **`Must` functions** on input known to be valid in advance `[g #must-functions]`.
- **Inside a parser or interpreter,** to unwind deep recursion with `recover`, as `encoding/json` and `text/template` do, provided "these panics are never allowed to escape across package boundaries" `[eg #recover]` `[bp #when-to-panic]` (Invariant 8).

Don't recover panics from other packages' code to keep a service running unless you have a concrete reason. A recovered panic hides a bug. `net/http` recovers per request, and that is a deliberate exception.
