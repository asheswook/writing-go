# Conventions

These rules are mechanical. The ones a tool enforces are not listed here: `gofmt`/`goimports`, `go fix` (`any`), and revive (`package-naming`, `var-naming`, `receiver-naming`, `error-strings`, `indent-error-flow`, `context-as-argument`, `dot-imports`) cover formatting, MixedCaps and initialisms, receiver names, error-string case, `else` after `return`, ctx position and dot imports `[crc]`. See [tooling.md](tooling.md). The rest need review:

| Rule | Source |
|---|---|
| No stutter: write `bufio.Reader` (not `BufReader`), `widget.New` (not `widget.NewWidget`) and `db.Load` (not `db.LoadFromDatabase`) | `[eg #package-names]` `[g #repetition]` |
| No `k` prefix on constants. Name a constant for its role, not its value | `[g #constant-names]` |
| Getters have no `Get` prefix: `Owner()`, `SetOwner()`. Use `Fetch` or `Compute` when the call is expensive or can fail. Keep `Get` when the domain uses the word (HTTP GET) | `[eg #Getters]` `[g #getters]` |
| A one-method interface is named method + `-er`. Use canonical method names (`String`, not `ToString`) | `[eg #interface-names]` |
| Name length follows scope. Keep the type out of the name: `users`, not `userSlice` | `[crc #variable-names]` `[g #variable-names]` |
| Avoid role suffixes such as `Manager`, `Helper`, `Util`, `Impl`, `Base`, `Wrapper` and `Factory`. Delete the suffix; if the name still works, the suffix carried nothing, and if it does not, find the real noun (`Pool`, `NewClient`). `Builder` and `Handler` are real nouns | `[house]` |
| Imports: standard library in the first group. Don't rename an import unless names collide. Use blank imports only in `main` or tests | `[crc #imports]` `[crc #import-blank]` |
| A package comment sits directly above `package`. In `main` it may start "Binary x", "Command x" or "Program x" | `[crc #package-comments]` |
| Prefer nil slices (`var s []T`). With `encoding/json` v1, use an empty literal when JSON must be `[]`; json/v2 encodes nil as `[]` by default | `[crc #declaring-empty-slices]` |
| Struct literal fields that are zero may be omitted when clarity is not lost | `[g #zero-value-fields]` |
| Named results are for documentation or for deferred modification, not to avoid declaring a variable. Use naked returns only in very short functions | `[crc #named-result-parameters]` |
| No fixed line-length limit. Break lines where the meaning breaks | `[crc #line-length]` `[g #line-length]` |
