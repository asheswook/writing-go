# Principles

## Order of authority

When sources conflict, the earlier one in this list wins.

1. **The Go specification, and the documentation of the package you are calling.** This covers behaviour, such as what `maps.Keys` returns or what a `sync.WaitGroup.Go` function is not allowed to do.
2. **[Go Code Review Comments]** (CRC). The Go wiki keeps it current.
3. **[Google Go Style Guide]**, *Guide* and *Decisions*. Google labels these normative.
4. **[Effective Go]**. It is still the best explanation of core idioms. Its own banner says it "was written for Go's release in 2009 and is not actively updated" and does not cover generics or modules. Where it conflicts with 2 or 3, they win. The known conflict is that `#generality` allows constructors to return interfaces, while CRC `#interfaces` says to return concrete types.
5. **Google *Best Practices***. Google itself says "These best practices are not canonical." Use it for reasoning and examples.
6. **This guide's [house] rules.** They apply only where the sources above are silent or leave a choice open.

The standard library is the first place to look for an existing pattern (Effective Go `#examples`). It is not infallible. Some of it predates current guidance, for example in-band error values in `strings` (CRC `#in-band-errors`).

[Effective Go]: https://go.dev/doc/effective_go
[Go Code Review Comments]: https://go.dev/wiki/CodeReviewComments
[Google Go Style Guide]: https://google.github.io/styleguide/go/

## Core values

Google lists them in order of importance: **clarity, simplicity, concision, maintainability, consistency** (guide `#style-principles`). Two corollaries from the same guide decide most cases:

- **Least mechanism** (guide `#least-mechanism`) [src]. Prefer, in this order: a core language construct, the standard library, a well-known library, then a new dependency.
- **Local consistency** (guide `#local-consistency`) [src]. Within a file or package, match what is already there for choices the guide leaves open. Consistency does not override an explicit rule.

## Reading a rule

Every rule is a default, and each one says why it exists. When that reason does not hold where you are, take the other choice and leave one comment saying why. Unexpected code with a stated reason is information. Unexpected code without one makes the reader guess.

New code follows this guide. Do not restyle untouched surrounding code inside an unrelated change, because that makes review harder. If the surrounding code consistently does something else and your code would stand out, matching it is acceptable. Raise the style question separately.

## Not Java

"A straightforward translation of a C++ or Java program into Go is unlikely to produce a satisfactory result" (Effective Go `#introduction`).

Most Java-shaped Go is a sensible answer to a constraint that Java has and Go does not. Before you reach for a pattern, name the constraint it answers and check whether you have that constraint here.

| Java constraint | Habit it produces | What Go has instead |
|---|---|---|
| A class must declare the interfaces it implements | An interface per class, `FooImpl` | Implicit satisfaction: a consumer declares an interface later, without touching the type |
| No functions outside classes | `StringUtils`, static helper classes | Package-level functions in the package that owns the subject |
| Failures are thrown | Exception hierarchies, catch-all handlers | `error` values that are returned and inspected |
| Constructors are positional | Builders, telescoping constructors | Struct literals with field names, useful zero values |
| Frameworks assemble objects | DI containers, getters and setters everywhere | Plain arguments, with the wiring written in `main` |
| Threads are expensive | Executors, futures, callbacks | Goroutines, where a blocking call is the normal call |
| Inheritance is the reuse tool | Base classes, template methods | Functions, composition, small interfaces |

If you do have the constraint, the pattern is fine in Go too. [design.md](design.md) lists those cases next to each default.
