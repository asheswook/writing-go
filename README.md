# Go style

A general-purpose Go style reference for any project. It is not tied to one codebase or one Go version.

## Files

| File | Covers |
|---|---|
| [principles.md](principles.md) | Which sources win when they disagree, how to read a rule, and why Java-shaped Go happens |
| [design.md](design.md) | Packages, names, types, interfaces, construction, global state |
| [errors.md](errors.md) | Error values, wrapping, inspection, panic |
| [concurrency.md](concurrency.md) | Context, goroutine ownership, synchronization |
| [testing.md](testing.md) | Tests, fakes, comparisons, goldens |
| [modern.md](modern.md) | Language and standard-library features by Go version |
| [tooling.md](tooling.md) | `gofmt`, `go vet`, `go fix`, linters |
| [sources.md](sources.md) | Primary sources with anchors, plus observations from exemplar repositories |

## Rule labels

Each rule has a label:

- **[src]** means a primary source states the rule. The anchor is given next to it.
- **[house]** means this guide chose the rule. It does not claim a source for it, and the reason is written next to it.

## Before finishing a change

Work through these questions in order. An unclear answer is a reason to look again. It is not automatically a defect.

1. If I delete this type, interface, package or layer and let the caller do the work, what do I lose?
2. Does this interface have a consumer that needs it today, or two real implementations?
3. Read at the call site next to its package name, does the identifier still say something?
4. Who waits for this goroutine, and what stops it?
5. If this error reaches a caller, can the caller tell what failed and decide what to do?
6. Does `go vet ./...` pass? Is `go fix -diff ./...` clean, given the module's Go version?
