# Design: packages, names, types

## Packages

- **A package is named for what it provides.** Short, lower case, one word, with no underscores or mixedCaps (Effective Go `#package-names`) [src].
- **Avoid meaningless names.** That includes `util`, `common`, `misc`, `api`, `types` and `interfaces` (CRC `#package-names`) [src], and `utility`, `helper`, `model` and `testhelper` (Google decisions `#package-names`) [src].
  - Google BP `#util-packages` allows such a word *as part of* a name (`serverutil`).
  - Here we also avoid the standalone layer names `service`, `controller`, `repository`, `dao`, `dto` and `handlers`. **[house]** No linter catches them, and they name a layer rather than a subject.
- **Do not lay packages out by layer.** **[house]** A controller/service/repository/model layout spreads one feature over four packages, so nothing in it can stay unexported, and every package imports `model`. Group by subject instead, e.g. `user/`, `order/`, `cmd/<binary>/`.
  - **The other choice is right when** the boundary separates real dependencies, for example domain logic that must be importable without a database driver, or several storage backends. Name the package for what is inside it (`postgres`, `sqlite`), not for its layer.
- **Start with fewer packages.** **[house]** Splitting a package later is cheap; merging is not. A package earns a separate existence by having an API someone imports on its own, or dependencies the rest should not carry.
  - Exemplar: bbolt documents "only a few types in Bolt: DB, Bucket, Tx, and Cursor" (`doc.go`).
- **File size.** "There is no 'one type, one file' convention". Neither a single file of many thousands of lines nor many tiny files is a good idea (Google BP `#package-size`) [src].
- **Layout.** Use `cmd/<name>/` for binaries and `internal/` for code that is not a supported API ([Organizing a Go module](https://go.dev/doc/modules/layout)) [src]. `pkg/` and `src/` add nothing **[house]**.
- **An import cycle is a design signal.** **[house]** Usually two packages are really one, or a type lives on the wrong side. Do not create an `interfaces` package just to break the cycle.
  - **The other choice is right when** the interface is a protocol with many implementations. Then it can live in an implementation-free package (Google BP `#interface-ownership-and-visibility`) [src]. upspin's `upspin` package is an example.
- **Package comment.** Put it directly above the `package` clause with no blank line in between. In `package main`, start it with "Command name …" or "Binary name …" (CRC `#package-comments`) [src].

## Names

- **Judge a name at the call site, with the package name in front of it.**
  - Write `bufio.Reader`, not `BufReader`, and `ring.New` (Effective Go `#package-names`) [src].
  - Write `widget.New`, not `widget.NewWidget`, and `db.Load`, not `db.LoadFromDatabase` (Google decisions `#repetition`) [src].
- **MixedCaps everywhere, constants included.** An unexported constant is `maxLength`, not `MAX_LENGTH` (CRC `#mixed-caps`) [src]. Do not use a `k` prefix, and name a constant for its role, not its value (Google decisions `#constant-names`) [src].
- **Initialisms keep a consistent case:** `URL` or `url`, `ID`, `appID` (CRC `#initialisms`) [src].
- **Getters take no `Get` prefix.** Write `Owner()` and `SetOwner()` (Effective Go `#Getters`) [src]. Use `Fetch` or `Compute` when the call is expensive or can fail (Google decisions `#getters`) [src]. Keep `Get` when the domain uses the word, as in HTTP GET.
- **Avoid role suffixes.** **[house]** `Manager`, `Helper`, `Util`, `Impl`, `Base`, `Wrapper` and `Factory` usually describe a slot in a diagram. Delete the suffix and see whether the name still works:
  - If it does, the suffix carried nothing.
  - If it does not, find the real noun. A `ConnectionManager` is often a `Pool`, and a `ClientFactory` is often `NewClient`.
  - `Builder` (`strings.Builder`) and `Handler` (`http.Handler`) are real nouns.
- **Length follows scope** (CRC `#variable-names`) [src]. A loop index is `i`. Exported identifiers get descriptive names. Do not put the type in the name: `users`, not `userList` **[house]**.
- **Receivers** are one or two letters, the same in every method. Never `this`, `self` or `me` (CRC `#receiver-names`) [src]. Omit the name if it is unused (Google decisions `#receiver-names`) [src].
- **Single-method interfaces** are named with the method name plus `-er`, e.g. `Reader`, `Stringer` (Effective Go `#interface-names`) [src]. Use canonical method names and signatures: `String`, not `ToString`.

## Interfaces

- **The consumer declares the interface.** "Go interfaces generally belong in the package that uses values of the interface type… The implementing package should return concrete (usually pointer or struct) types" (CRC `#interfaces`) [src].

  ```go
  package billing

  // users is the part of the user store that billing needs.
  type users interface {
  	User(ctx context.Context, id string) (*user.User, error)
  }
  ```

  An unexported interface is the norm when only the declaring package uses it (Google decisions `#interfaces`) [src].
  - Do not give an interface the same name as a package you import. It shadows the package inside the file **[house]**.
- **Do not define an interface before it is used.** Do not define one on the implementor side "for mocking" (CRC `#interfaces`) [src]. Avoid interfaces named after patterns such as "service" or "repository" (Google decisions `#interfaces`) [src].
- **Keep interfaces small.** "Interfaces with only one or two methods are common in Go code" (Effective Go `#interfaces`) [src]. A large interface with one implementation is a concrete type with extra steps.
- **Return concrete types** (Google decisions `#interfaces`, GoTip #49) [src]. When the other choice is right, leave a comment saying which case applies:
  - The value is an `error`.
  - **The interface is the product.** A protocol has many independent implementations, such as `io.Writer`, `hash.Hash`, `age.Recipient` or `upspin.StoreServer`. The producer defines it (Google BP `#interface-ownership-and-visibility`) [src].
  - The function picks an implementation at run time, as `net.Dial` does by returning `net.Conn`.
  - The type exists only to implement the interface and has no other exported methods (Effective Go `#generality`) [src]. Example: `crc32.NewIEEE` returns `hash.Hash32`.
  - "We might swap the database someday" is not on this list **[house]**. If that day comes, the consumer adds the interface then. It costs no change to the implementation.
- **Compile-time conformance checks** (`var _ I = (*T)(nil)`) are for rare cases where nothing else would catch a break. "Don't do this for every type that satisfies an interface" (Effective Go `#blank_implements`) [src].

## Values and construction

- **Make the zero value useful** wherever that is cheap (Effective Go `#allocation_new`) [src].
  - Examples: `sync.Mutex`, `bytes.Buffer`, `errgroup.Group` ("A zero Group is valid"), `singleflight.Group` (lazily initialised map), and `tsnet.Server` (exported config fields with documented zero defaults).
  - When the zero value cannot work, provide `New`/`NewT` and say so in the doc comment. Example: `semaphore.NewWeighted(n)`, whose zero value has size 0.
- **Constructors take the required things as arguments and return the concrete type,** usually `*T`. Returning the address of a composite literal is idiomatic (Effective Go `#composite_literals`) [src].
- **Options.** Pick the simplest form that works, in this order:
  1. **A struct literal with named fields:** `&http.Server{Addr: ..., Handler: ...}`.
  2. **An option struct.** Use it when many callers set many options, or when options are shared across functions. A nil or zero option struct means "defaults" (bbolt's `Open(path, mode, *Options)`, pebble's `*Options`). Never put a `context.Context` in an option struct (Google BP `#option-structure`) [src].
  3. **Variadic functional options.** Use them when most callers set nothing, the set is large or growing, options take arguments or can fail, or users must supply their own (Google BP `#variadic-options`) [src].
  4. Builder chains (`NewX().WithA().WithB().Build()`) are not used **[house]**. Struct literals already do the job.
- **Export plain data.** If a field protects no invariant, export it. Keep a field unexported behind a method when direct access could break an invariant, when the value is computed, or when access needs a lock **[house, consistent with Effective Go `#Getters`]**.
- **Wire dependencies by passing arguments, in `main`.** No DI containers (fx, dig, wire) **[house]**. With plain arguments, the compiler checks the graph and go-to-definition finds every dependency.
  - Exemplar: tailscale uses no DI framework. It has a hand-written `tsd.System` registry of concrete subsystems that only `cmd/tailscaled`-level code imports.
- **Avoid global state.** "Libraries should not force their clients to use APIs that rely on global state" (Google BP `#global-state`) [src]. Mutable package variables, singletons, and `init()` that does I/O or registration hide a real dependency.
  - Not covered: constants, sentinel errors, and compiled regexps.
  - **The other choice is right for** a true plugin registry, as with `database/sql` drivers or `image` formats. A blank import of such a package belongs only in `main` or tests (CRC `#import-blank`) [src].
- **Embedding** promotes methods, but the receiver is the inner value (Effective Go `#embedding`) [src]. A base class or template method cannot be rebuilt with it. Share behaviour through a function that takes the varying part, or through a named field. HTTP middleware, `func(http.Handler) http.Handler`, is the model.
- **Enums.** A named type plus constants, and a `switch` where behaviour differs **[house]**. Use an `iota` int when only identity matters, and a string type when the value is persisted or crosses a wire.
- **Generics** are for code that is identical across types. Usually that means containers and algorithms. "If there is only one type being instantiated in practice, start by making your code work on that type" (Google decisions `#generics`) [src]. Do not use generics to build DSLs.
  - A generic repository (`Repository[T, ID]`) is the translated pattern to watch for **[house]**. Each entity's queries are different.
- **Pass values, not pointers, just to save bytes.** This does not apply to large structs or structs that may grow (CRC `#pass-values`) [src]. Do not copy a value whose methods are on `*T` (CRC `#copying`) [src].
- **Receiver type:** "if in doubt, use a pointer"; don't mix (CRC `#receiver-type`) [src].
- **Prefer nil slices:** `var s []T`. When JSON output must be `[]` rather than `null`, use an empty literal (CRC `#declaring-empty-slices`) [src].
- **Zero-value fields** may be omitted from struct literals when clarity is not lost (Google decisions `#zero-value-fields`) [src].

## Loops versus helpers

- **Write the loop.** **[house]** `slices` and `maps` deliberately have no `Map` or `Filter`. A loop can `break`, return an error mid-way, and shows its cost. Hand-written stream pipelines and libraries such as `samber/lo` are not used.
- **Do use** stdlib helpers that name one whole operation: `slices.Contains`, `slices.Index`, `slices.Sort`, `slices.Reverse`, `maps.Clone`, `min`, `max`, `clear`. Callback helpers such as `slices.IndexFunc` or `slices.SortFunc` are fine where they read better.
- **Do not rewrite `for k := range m` as `for k := range maps.Keys(m)`.** **[house]** Ranging a map never allocated a collection, so the rewrite only adds mechanism. Use `maps.Keys` when you pass it on, as in `slices.Sorted(maps.Keys(m))`.
- **Iterators (`iter.Seq`)** are for sequences that are lazy, large, unbounded or stoppable, such as cursors and pages, and for a container exposing its elements: the main method is `All`, with `Keys`, `Values`, `Backward` ([iter naming conventions](https://pkg.go.dev/iter#hdr-Naming_Conventions)) [src]. When the data is small and already in memory, return a slice **[house]**.

## Comments

- **Doc comments** go on every exported name, and on non-trivial unexported declarations. Write full sentences that begin with the name, optionally after an article (CRC `#doc-comments`, Google decisions `#doc-comments`) [src].
- **Explain why, invariants and contracts.** Do not narrate the next line.
  - Exemplars: errgroup's comment explaining why panics are not propagated; pebble's `REQUIRES:` and `NB:` markers; nats-server's `locksordering.txt`.
- **Document what callers need,** in the style of Google BP `#documentation-conventions`:
  - Concurrency safety, when it is not the default. Read-only operations are assumed safe.
  - Cleanup obligations.
  - The errors a function can return.
  - Do not restate that cancelling ctx interrupts the call.
