# Conventions

These rules are mechanical: no judgement is needed to apply them. Where a tool can enforce a rule, the **Tool** column names it. Configuration is in [tooling.md](tooling.md).

| Rule | Source | Tool |
|---|---|---|
| Format with `gofmt` or `goimports` | `[crc #gofmt]` | gofmt |
| Package names are short, lower case and one word, with no underscores or mixedCaps | `[eg #package-names]` | revive `package-naming` |
| No meaningless package names such as `util`, `common` or `misc` (see [design.md](design.md#packages)) | `[crc #package-names]` | revive `package-naming` |
| No stutter: write `bufio.Reader` (not `BufReader`), `widget.New` (not `widget.NewWidget`) and `db.Load` (not `db.LoadFromDatabase`) | `[eg #package-names]` `[g #repetition]` | review |
| MixedCaps everywhere, constants included: `maxLength`, not `MAX_LENGTH` | `[crc #mixed-caps]` | revive `var-naming` |
| No `k` prefix on constants. Name a constant for its role, not its value | `[g #constant-names]` | review |
| Initialisms keep a consistent case: `URL`/`url`, `ID`, `appID` (not `appId`) | `[crc #initialisms]` | revive `var-naming` |
| Getters have no `Get` prefix: `Owner()`, `SetOwner()`. Use `Fetch` or `Compute` when the call is expensive or can fail. Keep `Get` when the domain uses the word (HTTP GET) | `[eg #Getters]` `[g #getters]` | review |
| Receivers are one or two letters, the same in every method, and never `this`, `self` or `me`. Omit the name when it is unused | `[crc #receiver-names]` `[g #receiver-names]` | revive `receiver-naming` |
| A one-method interface is named method + `-er`. Use canonical method names (`String`, not `ToString`) | `[eg #interface-names]` | review |
| Name length follows scope. Keep the type out of the name: `users`, not `userSlice` | `[crc #variable-names]` `[g #variable-names]` | review |
| Avoid role suffixes such as `Manager`, `Helper`, `Util`, `Impl`, `Base`, `Wrapper` and `Factory`. Delete the suffix; if the name still works, the suffix carried nothing, and if it does not, find the real noun (`Pool`, `NewClient`). `Builder` and `Handler` are real nouns | `[house]` | review |
| Error strings start lower case and have no trailing punctuation | `[crc #error-strings]` | revive `error-strings` |
| `else` is not used after a `return` | `[crc #indent-error-flow]` | revive `indent-error-flow` |
| `ctx` is the first parameter | `[crc #contexts]` | revive `context-as-argument` |
| Imports: standard library in the first group. Don't rename an import unless names collide. Use blank imports only in `main` or tests | `[crc #imports]` `[crc #import-blank]` | goimports, review |
| No dot imports, except in a test that must break an import cycle | `[crc #import-dot]` | revive `dot-imports` |
| A package comment sits directly above `package`. In `main` it may start "Binary x", "Command x" or "Program x" | `[crc #package-comments]` | review |
| Prefer nil slices (`var s []T`). With `encoding/json` v1, use an empty literal when JSON must be `[]`; json/v2 encodes nil as `[]` by default | `[crc #declaring-empty-slices]` | review |
| Struct literal fields that are zero may be omitted when clarity is not lost | `[g #zero-value-fields]` | review |
| Prefer `any` over `interface{}` (Go ≥ 1.18) | `[g #use-any]` | `go fix` (`any`) |
| Named results are for documentation or for deferred modification, not to avoid declaring a variable. Use naked returns only in very short functions | `[crc #named-result-parameters]` | review |
| No fixed line-length limit. Break lines where the meaning breaks | `[crc #line-length]` `[g #line-length]` | review |
