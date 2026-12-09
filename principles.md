# Principles

## Order of authority

When two sources disagree, the one higher in this list wins.

1. **`[doc]`: the language spec, release notes, and the documentation of the package you are calling.** They decide behaviour. For example, the docs say `maps.Keys` returns an `iter.Seq`, and that `io.Reader` must return `io.EOF` unwrapped.
2. **`[crc]` Code Review Comments.** Lives on the Go wiki and is kept up to date.
3. **`[g]` Google Guide and Decisions**, which Google calls normative, and **`[tc]` Test Comments**. Test Comments is on the Go wiki, but it began as Google readability advice (golang/go#34384), and its last substantive edit was in 2022.
4. **`[eg]` Effective Go.** It is the primary source for the core idioms: names, interfaces and methods, data, embedding, channels. Its banner says it "was written for Go's release in 2009 and is not actively updated", and it does not cover generics or modules; for those, and where it conflicts with 2 or 3, they win. The apparent conflict over returning interfaces (`#generality` versus CRC `#interfaces`) is reconciled in [design.md](design.md#returning-interfaces).
5. **`[prov]` Go Proverbs.** Quoted for the idea, not as rules.
6. **`[bp]` Google Best Practices.** "These best practices are not canonical." It is good for reasoning and examples.
7. **`[house]`.** Used only where the sources above say nothing or leave a choice open. Every house rule states its reason. [sources.md](sources.md#where-we-differ) lists where this guide differs from the sources, and why.

The standard library is the first place to look for an existing pattern `[eg #examples]`. It is not infallible. Some of it predates current guidance, such as in-band error values in `strings` `[crc #in-band-errors]`.

## Core values

Google lists these in order: **clarity, simplicity, concision, maintainability, consistency** `[g #style-principles]`. The proverbs say the same more briefly: "Clear is better than clever", "A little copying is better than a little dependency" `[prov]`. Two corollaries settle most cases:

- **Least mechanism** `[g #least-mechanism]`. Prefer a core language construct, then the standard library, then a widely used library, and only then a new dependency. Google's own wording ends at "a core library in the Google codebase". We adapted it.
- **Local consistency** `[g #local-consistency]`. Within a file or package, match what is already there for choices this guide leaves open. Consistency does not override an invariant.

## Why Java-shaped Go happens

"A straightforward translation of a C++ or Java program into Go is unlikely to produce a satisfactory result" `[eg #introduction]`.

Almost every Java-shaped pattern answers a constraint that Java has and Go does not. When you feel pulled toward one, ask **which constraint it answers, and whether you have it here.** If not, the pattern is pure cost: more names, files and indirection.

| Java constraint | Habit it produces | What Go has instead |
|---|---|---|
| A class must declare the interfaces it implements | An interface per class, `FooImpl` | Implicit satisfaction: a type meets `io.Writer` without naming it, so an interface can be added later, at the one place that needs it |
| Swapping or mocking a class needs an interface | Ports and adapters: a `Store` port in every package, fakes behind them | Depend on the concrete type; test against the real one (a temp-dir database, `httptest`) |
| Methods live only on classes | Wrapper classes around a map or list; IDs passed to a service | Methods on any named type; a handle type per thing (`*sql.Tx`, `*bolt.Bucket`) |
| No functions outside classes | `StringUtils`, static helper classes | Package-level functions, in the package that owns the subject |
| Failures are thrown | Exception hierarchies, catch-all handlers | `error` values, returned and inspected |
| Constructors are positional | Builders, telescoping constructors | Struct literals with field names, useful zero values |
| Frameworks assemble objects | DI containers, getters and setters everywhere | Constructors called in order in `main` |
| Threads are expensive | Executors, futures, callbacks | Goroutines; the blocking call is the normal call |
| Inheritance is the reuse tool | Base classes, template methods | Functions, composition, small interfaces |
