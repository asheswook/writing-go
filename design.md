# Design

Each default here has a reason, says what ignoring it costs, and lists the cases where **the other choice is right**. Mechanical naming rules live in [conventions.md](conventions.md).

## Interfaces

**Default: the consumer declares a small interface. The producer returns a concrete type.** `[crc #interfaces]` `[g #interfaces]`

In Go, a type satisfies an interface implicitly. That makes an interface most useful as a statement by the *caller*: "I need something that can `Read`." The implementation never has to know the interface exists.

```go
package user

// Store persists users. Its zero value is not usable; see Open.
type Store struct{ db *sql.DB }

func Open(db *sql.DB) *Store { return &Store{db: db} }

func (s *Store) User(ctx context.Context, id string) (*User, error) { /* ... */ }
```

```go
package billing

// users is the part of the user store that billing needs.
type users interface {
	User(ctx context.Context, id string) (*user.User, error)
}

func charge(ctx context.Context, u users, id string, cents int64) error { /* ... */ }
```

The translated version has `user` export a `UserStore` interface with every method, an unexported `userStore` struct, and `New` returning the interface. That costs a second declaration of every method and hides the concrete type from callers. It still doesn't give `billing` what it wanted, which was a two-line dependency it could fake in a test.

**Deciding who owns the interface.** Go through these in order:

1. **Is there a consumer that needs to accept more than one implementation today?** A test fake counts only when the real dependency is impractical in tests (see [testing.md](testing.md#dependencies)); a fake you could replace with `httptest` or a temp-dir database doesn't count. If not, take the concrete type and add no interface. "Do not define interfaces before they are used" `[crc #interfaces]`. Adding one later costs nothing, because the implementation doesn't change.
2. **Is it used only inside the consumer package?** Then declare it unexported there, with only the methods that package calls `[g #interfaces]`.
3. **Does it appear in an exported signature, such as a parameter of an exported constructor or function?** Then it is part of your API, so **export it** from the consumer package (small, documented, named for behaviour) `[house]`. The reason: an unexported type in an exported signature can't be named by callers or shown properly in godoc, and readers have to reverse-engineer the method set from prose. The stdlib does this once in about 13,700 exported functions. A one-method dependency can be a **function value** instead (`now func() time.Time`, `send func(ctx, msg) error`). The `iface` linter (`unexported`) flags this case.

   ```go
   package notify

   // Templates looks up message templates. *sqlstore.Store and the
   // in-memory map in this package's tests both satisfy it.
   type Templates interface {
   	Template(ctx context.Context, id string) (Template, error)
   }

   // New returns a Notifier that renders templates from t and sends through chans in order.
   func New(t Templates, chans ...Channel) *Notifier { /* ... */ }
   ```
4. **Is the interface the product?** That is, a protocol that many independent packages implement, such as `io.Writer`, `http.Handler`, `database/sql/driver.Driver`, `age.Recipient` or `upspin.StoreServer`. Then the producer defines it, in an implementation-free package if that avoids import cycles `[bp #interface-ownership-and-visibility]`.

**Size.** "Interfaces with only one or two methods are common in Go code" `[eg #interfaces]`. A large interface with one implementation is a concrete type with extra steps, and every fake must implement all of it. At a plug-in point, keep the policy in your package and ask the plug-in for the minimum: a cache backend stores and returns values (`Get`, `Set`, `Delete`), while TTL and eviction order stay in the cache `[house]`.

**Return concrete types** `[g #interfaces]`. `bufio.NewReader` returns `*bufio.Reader` and `os.Open` returns `*os.File`. Callers get every method and can still pass the value to anything that wants an `io.Reader`. New methods can be added later without breaking anyone `[crc #interfaces]`.

**When the other choice is right**:

- The value is an `error`.
- The function picks among implementations at run time, so no single concrete type exists: `net.Dial` returns `net.Conn`.
- Returning the concrete type would expose methods that let a caller break an invariant. Google's example is a rate-limited reader with an internal refill method `[bp #designing-effective-interfaces]`.
- The interface is the product (step 4 above). For example, `upspin/store/inprocess.New()` returns `upspin.StoreServer`.
- Chaining or command-style APIs where the interface is the contract. Google's Decisions accept "command, chaining, factory, and strategy patterns". In our experience these are exactly the patterns translated code reaches for first, so here they need a reason beyond being a pattern `[house]`.

"We might swap the database someday" is not on this list. If that day comes, the consumer adds a three-line interface then.

**Conformance checks** (`var _ I = (*T)(nil)`) are for rare cases where nothing else would catch a break: "Don't do this for every type that satisfies an interface" `[eg #blank_implements]`.

**Interfaces only for mocking.** "Do not define interfaces on the implementor side of an API 'for mocking'" `[crc #interfaces]`. Do not wrap clients in new interfaces "just for the sake of abstraction or testing" `[g #interfaces]`. See [testing.md](testing.md#dependencies).

## Packages

**Default: a package is named for what it provides, and holds one subject.** Do not split a subject by layer. `[house]`, building on `[crc #package-names]` and `[g #package-names]`

The layered layout carried over from Java looks like this:

```
internal/
  controller/   user_controller.go   order_controller.go
  service/      user_service.go      order_service.go
  repository/   user_repository.go   order_repository.go
  model/        user.go              order.go
```

It has real costs in Go:

- One feature is spread across four packages, so none of it can be unexported.
- Every package imports `model`.
- Every change touches every directory.
- Package names tell the reader nothing at the call site: `service.UserService` says no more than `user.Store`.

We lean toward this instead:

```
cmd/shopd/main.go
internal/
  user/    user.go   store.go   http.go
  order/   order.go  store.go   http.go
```

**Package names.** "Avoid meaningless package names like util, common, misc, api, types, and interfaces" `[crc #package-names]`; also `utility`, `helper`, `model`, `testhelper` `[g #package-names]`. revive's `package-naming` catches most of them, including `api`, `helpers` and `models` when `check-extra-bad-name` is on, but not `helper` or `model`. Such a word can be *part* of a name, as in `serverutil` `[bp #util-packages]`. The test to apply `[house]`: can you describe the package's API in one sentence without "and", and does `pkg.Name` read well at a call site?

**Start with fewer packages** `[house]`. Splitting a package later is cheap. Merging packages after other code has come to depend on the split is not. A package earns a separate existence when someone wants to import its API on its own, or when the rest of the code should not have to carry its dependencies.

**An import cycle is a design signal** `[house]`. Usually two packages are really one, or a type sits on the wrong side. Creating an `interfaces` package to break the cycle silences the compiler without fixing the design.

**One type per concept** until the representations really differ `[house]`. `UserEntity`, `UserModel` and `UserDTO` plus a mapper between three identical structs is work with no payoff. **But** at an *external* boundary whose contract differs from your domain type (a payment provider's request body, a public JSON API, a database row with different nullability), declare a separate type and write a plain conversion. Otherwise every internal change silently changes someone else's contract.

**File size.** "There is no 'one type, one file' convention." Avoid both single files of many thousands of lines and many tiny files `[bp #package-size]`.

**Layout** `[doc: go.dev/doc/modules/layout]`. A module with one command can have `main.go` at the root. Several commands typically go under `cmd/<name>/`. Code that is not a supported API goes in `internal/`. A library lives at the module root. Extra path elements like `pkg/` or `src/` add a directory level and say nothing about what is inside `[house]`.

**When the other choice is right.** A boundary between domain logic and a storage driver is valuable when there are several backends, or when the domain should be importable without the driver. Name the package for what is inside it (`postgres`, `sqlite`), not for its layer. A layer word is fine when it is the domain's own term: a package that implements a gRPC service may call its type `Service`.

## Construction and values

**Default: make the zero value useful. When it can't be, provide `New` and return `*T`.** `[eg #allocation_new]` `[eg #composite_literals]`

- Zero values that work as they are: `sync.Mutex`, `bytes.Buffer`, `http.Client` (its zero value is `DefaultClient`, which has no timeout), `errgroup.Group` ("A zero Group is valid"), `singleflight.Group`, `tsnet.Server`.
- When the zero value cannot work, write a constructor that takes the required things as arguments and say so in its doc comment. Example: `semaphore.NewWeighted(n)`.

**Options.** Take the first of these that fits:

1. **Struct literal with named fields:** `&http.Server{Addr: ":8080", Handler: mux, ReadHeaderTimeout: 5 * time.Second}`.
2. **Option or config struct.** A nil or zero value means "defaults": `bolt.Open(path, 0o600, &bolt.Options{Timeout: time.Second})`. Never put a `context.Context` in it `[bp #option-structure]`.
3. **Variadic functional options.** Use them when most callers set nothing, the set of options is large or growing, options take arguments or can fail, or users must be able to supply their own `[bp #variadic-options]`.

Builder chains (`NewX().WithA().Build()`) answer Java's positional constructors. Go has struct literals, so builders rarely earn their place `[house]`. **The other choice is right** when building needs ordered, validated steps that a literal can't express, as with `strings.Builder` accumulating data.

**Export plain data** `[house]`, consistent with `[eg #Getters]`. If a field has no invariant to protect, export it. A `Timeout()`/`SetTimeout()` pair around an unexported field is two methods doing a field's job. Keep a field unexported behind a method when direct access could break an invariant, when the value is computed, or when access needs a lock.

**Default: test seams stay out of the exported API** `[house]`, building on `[g #interfaces]` ("Do not define back doors or export test double implementations… solely for testing"). Prefer, in order:

- pass the value as an argument (`limiter.Allow(id, now)`),
- an unexported field that tests in the same package set,
- testing through the real implementation.

Exported hooks that exist only so tests can reach in (`Options.Sleep`, a `SetTestMode`) become API you must support. **The other choice is right** when callers outside the package also need the knob. An exported field where nil means the default is then a normal API: `tls.Config.Time` ("If Time is nil, TLS uses time.Now") and `x509.VerifyOptions.CurrentTime`.

**Wiring is passing arguments in `main`** `[house]`.

```go
func main() {
	if err := run(context.Background(), os.Args[1:], os.Stdout); err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
}

func run(ctx context.Context, args []string, stdout io.Writer) error {
	ctx, stop := signal.NotifyContext(ctx, os.Interrupt, syscall.SIGTERM)
	defer stop()
	cfg, err := parseFlags(args)
	if err != nil {
		return err
	}
	db, err := sql.Open("sqlite", cfg.DSN)
	if err != nil {
		return err
	}
	defer db.Close()
	users := user.Open(db)
	srv := &http.Server{
		Addr:              cfg.Addr,
		Handler:           user.Handler(users),
		ReadHeaderTimeout: 5 * time.Second,
	}
	return serve(ctx, srv) // see concurrency.md for Serve + Shutdown
}
```

The whole dependency graph is visible, the compiler checks it, and go-to-definition answers "where does this come from". A `run` function that takes its arguments and writers can be tested. Flags and environment variables are parsed in `main`/`run` and passed down, not read inside libraries `[g #flags]`. Parse flags before loading any config file, then overlay the flags that were set (`flag.Visit`), so that `--help` and flag errors never depend on a config file. A missing optional config is not an error `[house]`. DI containers (fx, dig, wire) trade that visibility for less typing in `main`, and `main` is rarely where typing hurts. **The other choice is right** for a very large program with hundreds of components, where generated wiring may pay off. Make that choice knowingly.

**Global state** `[bp #global-state]`. "Libraries should not force their clients to use APIs that rely on global state." Package-level variables that change after start-up, singletons, and `init()` functions that do I/O or registration make the dependency real but invisible. Constants, sentinel errors, compiled regexps and immutable lookup tables are not what this rule is about. **The other choice is right** for a true plugin registry (`database/sql` drivers, `image` formats). The blank import that triggers registration belongs only in `main` or in tests `[crc #import-blank]`, and the package that needs a driver documents that requirement.

**Embedding** promotes methods, but the receiver is still the inner value `[eg #embedding]`. You can't rebuild a base class or a template method with it. Share behaviour with a function that takes the varying part, or with a named field. HTTP middleware, `func(http.Handler) http.Handler`, is the model. Embedding to promote a few fields or methods for convenience is fine when the outer type really offers them as its own.

**Money** is held as integer minor units (cents), never `float64` `[house]`. Durations are `time.Duration`.

**Enums** `[house]`. Use a named type plus constants. Use an `iota` int when only identity matters, and a string type when the value is persisted or crosses a wire. Put the differing behaviour in a `switch`, not in methods on each value.

**Values or pointers.** Don't pass pointers "just to save a few bytes". That advice doesn't apply to large structs or to structs that may grow `[crc #pass-values]`. Never copy a value whose methods are on `*T` `[crc #copying]`. For receivers: "if in doubt, use a pointer", and don't mix value and pointer receivers on one type `[crc #receiver-type]`.

## Generics, iterators and loops

**Default: write concrete code. Reach for a type parameter only when you are about to write the same body again for another type.** `[g #generics]`

- "If there is only one type being instantiated in practice, start by making your code work on that type without using generics at all."
- **Interface parameter or type parameter?** If the code only calls methods on the value, an interface parameter says the same thing more simply: `func Copy(dst io.Writer, src io.Reader)`, not `func Copy[W io.Writer, R io.Reader](dst W, src R)`. Type parameters fit code that is identical for every type and calls no methods on it: containers, and functions over slices and maps of anything.
- Constraints: use `comparable`, `cmp.Ordered`, or a small union. Do not invent constraint hierarchies.
- Do not use generics to invent DSLs or error-handling frameworks `[g #generics]`. The translated pattern to watch for is a generic repository (`Repository[T, ID]` with `FindByID`/`Save`). The instantiations share only their signatures, because each entity's queries differ.

**Keep loops as loops** `[house]`.

```go
var names []string
for _, u := range users {
	if u.Active {
		names = append(names, u.Name)
	}
}
```

A loop can `break` and can return an error from the middle. It also makes its cost visible, and every Go reader expects it. The `slices` and `maps` packages deliberately have no `Map` or `Filter`. Use the standard helpers that name one whole operation: `slices.Contains`, `slices.Index`, `slices.Sort`, `slices.Reverse`, `maps.Clone`, `min`, `max`, `clear`. Helpers that take a callback (`slices.IndexFunc`, `SortFunc`) are a judgment call; use whichever reads better at that spot. Do not rewrite `for k := range m` as `for k := range maps.Keys(m)`, because ranging a map never allocated anything. Use `maps.Keys` when you pass it somewhere, as in `slices.Sorted(maps.Keys(m))`.

**Iterators** (`iter.Seq`, Go ≥ 1.23) fit sequences that are lazy, large, unbounded or may be stopped early, such as rows from a cursor or pages from an API, and a container exposing its elements. By convention a container's main iterator is a method named `All` [doc: `iter`]. When the data is small and already in memory, return a slice: it can be indexed, measured, sorted and ranged over twice.

**Generic methods** (Go ≥ 1.27) fill one gap: an operation on a generic container that needs one more type parameter than the receiver has. A chain like `xs.Map(f).Filter(g)` is the stream style again with different punctuation `[house]`.

**When the other choice is right.** In a real data-processing library, lazily evaluated pipeline stages are the product, so iterators are the right tool. For data structures used with many element types, generics are the right tool.

## Exported API

**Default: an exported identifier is a promise. Export less, and export it on purpose.** `[house]`, with the reasons from `[crc #interfaces]` and `[bp #adding-information-to-errors]`

- Returning a concrete type lets you add methods later. Returning an interface does not, because every implementation would break.
- An option struct lets you add fields. A positional parameter list does not.
- `%w` makes the wrapped error part of your contract (see [errors.md](errors.md#wrapping)).
- Exported fields can't later be guarded by a lock or validated. Export them when no invariant exists, and keep them unexported once one does.
- Packages that are not meant to be imported from outside go under `internal/`.

## Comments

- Doc comments go on every exported name, and on non-trivial unexported declarations. They are full sentences that begin with the name, optionally after an article `[crc #doc-comments]` `[g #doc-comments]`. Syntax: [go.dev/doc/comment](https://go.dev/doc/comment).
- Explain why: invariants, contracts, and what the reader can't see. Don't narrate the next line. Good examples:
  - errgroup's comment explaining why panics are not propagated
  - pebble's `REQUIRES:` and `NB:` markers
  - nats-server's `locksordering.txt`
- Document what callers need `[bp #documentation-conventions]`:
  - Concurrency safety, when it differs from the default. Read-only operations are assumed safe and mutating ones are not.
  - Cleanup obligations.
  - Which errors can be returned.
  - Do not restate that cancelling ctx interrupts the call.
