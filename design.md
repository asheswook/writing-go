# Design

Each default here has a reason and lists the cases where **the other choice is right**. [shapes.md](shapes.md) shows the common wrong turns side by side. Mechanical naming rules live in [conventions.md](conventions.md).

## Types and methods

**Default: model the thing the caller works with as a type, and make operations its methods.** `[eg #methods]` `[house]`

Look at how the standard library and bbolt let you talk to storage:

```go
db, err := bolt.Open(path, 0o600, nil)      // *bolt.DB
err = db.Update(func(tx *bolt.Tx) error {    // *bolt.Tx
	b, err := tx.CreateBucketIfNotExists([]byte("users"))
	if err != nil {
		return err
	}
	return b.Put([]byte(id), data)           // *bolt.Bucket
})
```

```go
tx, err := db.BeginTx(ctx, nil)              // *sql.DB → *sql.Tx
rows, err := tx.QueryContext(ctx, q, args...) // *sql.Tx → *sql.Rows
for rows.Next() { /* rows.Scan(...) */ }
```

Each step returns a value that *is* the next thing you work with, and that value carries its own scope. `Bucket.Put` does not take a bucket name, and `Tx.QueryContext` does not take a transaction ID (`_refs/etcd-io_bbolt/tx.go`, `bucket.go`; `database/sql/sql.go`). `http.Client.Do(req)` works the same way: the request is a value, not ten parameters.

The translated version passes the scope as a string to every method of a flat service: `Put(ctx, workspace, bucket, key, value)`. When the same identifier is the first parameter of most functions in a package, it wants to be a type:

```go
ws := store.Workspace("acme")          // cheap; holds the store and the name
snap, err := ws.Snapshot(ctx)
err = ws.Forget(ctx, ids)
```

The identifier is checked once, and a caller holding a `*Workspace` cannot reach another workspace by passing the wrong string.

**Methods go on any named type, not only structs** `[eg #pointers_vs_values]` `[eg #interface_methods]`. A method can be attached to any type you declare, except a pointer or interface type:

| Type | Method | Where |
|---|---|---|
| `time.Duration` (int64) | `String`, `Round` | `time/time.go` |
| `http.Header` (map) | `Get`, `Set`, `Clone` | `net/http/header.go` |
| `sort.IntSlice` (slice) | `Len`, `Less`, `Swap`, `Sort` | `sort/sort.go` |
| `http.HandlerFunc` (func) | `ServeHTTP` | `net/http/server.go` |
| `fs.FileMode` (uint32) | `String`, `IsDir`, `Perm` | `io/fs/fs.go` |

If the data is a map or a slice, put the methods on a named type of it, not on a one-field struct. The Go blog's `stringset` example ends exactly there: `type Set map[string]bool` with `func (s Set) Sort() []string` `[doc: go.dev/blog/package-names]`.

**Pointer or value receiver** `[eg #pointers_vs_values]` `[crc #receiver-type]`. Value methods can be called on values and pointers; pointer methods only on pointers (or addressable values). So the method set decides what satisfies an interface: with `func (p *ByteSlice) Write(...)`, only `*ByteSlice` is an `io.Writer`, and you write `fmt.Fprintf(&b, ...)`. Use a pointer receiver when the method mutates, when the struct holds a `sync.Mutex` or similar, or when it is large; "if in doubt, use a pointer". Maps, funcs and chans are already references and take value receivers. Don't mix receiver kinds on one type. Never copy a value whose methods are on `*T` `[crc #copying]`.

## Interfaces

**Default: an interface names a behaviour that several types share, and the smaller it is the more useful it is.** `[eg #interfaces]` `[prov]`

"Interfaces in Go provide a way to specify the behavior of an object: if something can do this, then it can be used here." "Interfaces with only one or two methods are common in Go code" `[eg #interfaces]`. "The bigger the interface, the weaker the abstraction" `[prov]`: every method you add is one more thing each implementation must do and one fewer type that qualifies. `io.Reader` is satisfied by files, network connections, buffers, decompressors and HTTP bodies because it asks for one method. A five-method `Store` interface is satisfied by your store.

**Use the standard interfaces first.** Before declaring an interface, check whether the behaviour already has a name, and implement that instead:

| Behaviour | Interface | Who accepts it |
|---|---|---|
| produces or consumes bytes | `io.Reader`, `io.Writer`, `io.Closer`, `io.ReaderAt`, `io.WriterTo` | `io.Copy`, `bufio`, `gzip`, `json.NewDecoder`, `http` bodies, `fmt.Fprintf` |
| prints itself | `fmt.Stringer` | every `%v` and `%s` |
| has a text form | `encoding.TextMarshaler`/`TextUnmarshaler` | JSON map keys and strings, `flag.TextVar`, `slog` |
| is sortable | `sort.Interface` (or just `slices.SortFunc`) | `sort.Sort`, `container/heap` |
| serves HTTP | `http.Handler` | `ServeMux`, every middleware, `httptest` |
| is a file system | `fs.FS` | `http.FileServerFS`, `template.ParseFS`, `fstest.TestFS` |
| failed | `error` | everything |

A type that implements `String`, `MarshalText` and `WriteTo` plugs into large parts of the standard library at once. One type satisfies many interfaces: `bytes.Buffer` is a `Reader`, `Writer`, `ReaderFrom`, `WriterTo`, `ByteScanner` and `Stringer` (`bytes/buffer.go`). The interface names are `-er` agent nouns, and canonical methods (`Read`, `Write`, `Close`, `String`) keep their canonical signatures `[eg #interface-names]`.

**Compose by embedding.** Larger interfaces are unions of small ones: `io.ReadWriter` is `Reader` plus `Writer`, `hash.Hash` embeds `io.Writer` (`io/io.go`, `hash/hash.go`). Ask for the union only where you need both. On the implementation side, embedding structs promotes their methods, so the outer type satisfies the interfaces without forwarding code `[eg #embedding]`:

```go
// ReadWriter stores pointers to a [Reader] and a [Writer].
// It implements [io.ReadWriter].
type ReadWriter struct {
	*Reader
	*Writer
}
```

(`bufio/bufio.go`.) The receiver of a promoted method is still the inner value. Embedding is not inheritance: you cannot override a method that the inner type calls on itself, so there is no template-method pattern. Embed when the outer type really offers the inner type's methods as its own; otherwise use a named field.

**Adapt functions with a method on a func type** `[eg #interface_methods]`. `http.HandlerFunc` lets any `func(ResponseWriter, *Request)` be a `Handler`:

```go
type HandlerFunc func(ResponseWriter, *Request)

func (f HandlerFunc) ServeHTTP(w ResponseWriter, r *Request) { f(w, r) }
```

Pair a one-method interface you declare with such a func type, and callers can pass a closure.

**Borrow a method set by conversion** `[eg #conversions]`. A value can be converted to another named type with the same underlying type to use that type's methods: `sort.IntSlice(s).Sort()`, `http.HandlerFunc(f)`. Inside a `String` method, convert to the underlying type (`string(m)`, `[]int(s)`) before calling `Sprintf`, or it recurses forever `[eg #printing]`.

**Upgrade through optional interfaces** `[eg #interface_conversions]`. Accept the small interface; check with a type assertion for a richer one and use it when present. `io.Copy` uses `WriterTo` or `ReaderFrom` if either side has one (`io/io.go`, `copyBuffer`); `io.WriteString` checks for `StringWriter`; `database/sql` checks each driver connection for `QueryerContext`, `ConnBeginTx` and others (`database/sql/sql.go`, `queryDC`); age checks a `Recipient` for `RecipientWithLabels` (`_refs/FiloSottile_age/age.go`). The required interface stays at one method; capable implementations do more. Use comma-ok (`v, ok := x.(T)`) unless a failed assertion is a bug; use a type switch for several cases.

### Returning interfaces

Two sources that seem to disagree agree on the case that matters:

- "Return concrete types" `[crc #interfaces]` `[g #interfaces]`: `bufio.NewReader` returns `*bufio.Reader`, `os.Open` returns `*os.File`. The caller gets every method and can still pass the value to anything that wants an `io.Reader`.
- "If a type exists only to implement an interface and will never have exported methods beyond that interface … the constructor should return an interface" `[eg #generality]`: `crc32.NewIEEE` and `adler32.New` return `hash.Hash32`, `cipher.NewCTR` returns `cipher.Stream` (`hash/crc32/crc32.go`, `crypto/cipher/ctr.go`). Swapping CRC-32 for Adler-32 changes one constructor call.

The second applies when the interface already exists, is standard or is the package's product, and the implementation adds nothing. That is rare for your own code. Return the concrete type by default. Return an interface when: the value is an `error`; the function picks among implementations at run time (`net.Dial` returns `net.Conn`); the implementation is one of a family behind a standard interface (`hash.Hash32`, `cipher.Stream`); or the concrete type has methods a caller could use to break an invariant `[bp #designing-effective-interfaces]`. Google's Decisions also accept "command, chaining, factory, and strategy patterns"; those are what translated code reaches for first, so here they need a reason beyond being a pattern `[house]`.

### When to declare a new interface

**Declare an interface when different types are actually used interchangeably by the same code, today.** `[bp #avoid-unnecessary-interfaces]` `[crc #interfaces]`

Real cases:

- **A protocol that many independent packages implement.** `io.Writer`, `http.Handler`, `database/sql/driver.Driver`, `age.Recipient`, `fs.FS`. The package that defines the protocol owns it and documents it, including errors and concurrency `[bp #interface-ownership-and-visibility]`.
- **One function that handles several concrete types you have.** A `render(w io.Writer, …)` that writes to files, buffers and responses. Google's example is code that works with both `json.Encoder` and `gob.Encoder` `[bp #avoid-unnecessary-interfaces]`.
- **A plug-in point** in a library, where users supply the implementation. Keep the policy in your package and ask the plug-in only for the mechanism, in as few methods as possible: age's `Recipient` and `Identity` have one method each `[house]`.

Not reasons:

- "This package depends on that package." A dependency on one concrete type is expressed by importing it. See [Dependencies](#dependencies).
- "We might swap the database." If that day comes, add the interface then, at the one point that swaps. The implementation does not change, because satisfaction is implicit `[crc #interfaces]`.
- "So that I can mock it." See [testing.md](testing.md#dependencies). "Do not define interfaces on the implementor side of an API 'for mocking'" `[crc #interfaces]`; don't wrap clients in interfaces "just for the sake of abstraction or testing" `[g #interfaces]`.
- "It's a service / repository." "Focus on the required behavior rather than just abstract named patterns like 'service' or 'repository'" `[g #interfaces]`.

When an interface is warranted and only one package uses it, declare it there, unexported, with only the methods that package calls `[g #interfaces]`. **More than three methods is a warning sign** `[house]`: either it mirrors one concrete type (delete it and take the type), or it bundles behaviours that should be separate small interfaces. Embedding one interface in another so that one parameter can satisfy several packages' needs is the same mistake twice. `context.Context` (4) and `net.Conn` (8) are protocols with many implementations, which is what earns their size.

**Conformance checks** (`var _ I = (*T)(nil)`) are for the rare case where nothing else would catch a break, such as `json.Marshaler` on a type the encoder only finds by assertion: "Don't do this for every type that satisfies an interface" `[eg #blank_implements]`.

## Dependencies

**Default: depend on concrete types. Pass a function value when you need one operation.** `[house]`, following `[bp #avoid-unnecessary-interfaces]`

```go
// Grow adds the exchanges to the tree, using emb for vectors.
func Grow(ctx context.Context, ws *sqlite.Workspace, emb *embed.Client, ids []string) error
```

Go-to-definition lands on the code that runs, no method is declared twice, and the parameter list says what `Grow` uses.

**Two backends.** When there really are two implementations of storage (SQLite for local use, Postgres for servers), choose one of these, in this order:

1. **Make the difference internal.** One concrete `Store` type whose methods are written once, with the parts that differ (SQL dialect, placeholder syntax, upsert form) behind a small unexported value inside it. `database/sql` is the model: one `*sql.DB` type for every database, with the variation in a `driver.Driver` the user never calls directly. Google's Best Practices cite exactly this: "the standard database/sql library exports a single concrete DB type instead of forcing an interface to handle types like MySQLDB and OracleDB" `[bp #designing-effective-interfaces]`.
2. **One small interface at the point of substitution.** If the two backends really differ in code, declare *one* interface in the package that chooses between them, with the few operations that differ. Not one per consuming package.

What to avoid is the third option that the mechanical reading of "the consumer declares the interface" produces: each consuming package declaring its own `Store` that lists the methods it calls, a fourth package embedding three of those to make a bigger one, and `//nolint:interfacebloat` on the result. That is ports and adapters: each method declared again in every port, ports that drift, and no abstraction, because each describes one concrete type. See [shapes.md](shapes.md#ports-per-package).

**One operation: a function value.** `send func(context.Context, Message) error`, `bolt.DB.Update(fn func(*Tx) error)`. Any closure satisfies it.

**Don't build "service" structs** `[house]`. A struct whose fields are its dependencies (`Store`, `Embedder`, `Model`, `Log`) and whose methods each forward to one of them, constructed once in `main` and passed everywhere, is a DI container written by hand. Write functions that take what they use. A type earns its existence by holding state that its methods maintain (a cache, a connection pool, a counter, a lock), not by holding other objects.

**When the other choice is right.** A library extension point (`http.RoundTripper`, `slog.Handler`) is an interface because users write implementations. A client for a remote system that tests cannot run (a payment provider) may be reached through one interface with the two or three calls you make, when an `httptest` server is not enough; see [testing.md](testing.md#dependencies).

## Data

**Make the zero value useful** `[eg #allocation_new]` `[prov]`. `bytes.Buffer`, `sync.Mutex`, `sync.WaitGroup`, `errgroup.Group` and `http.Client` work without initialisation, and so does any struct built from them (`SyncedBuffer` in Effective Go). This is advice about data and state. It does **not** mean "export the dependencies as fields and let the caller fill them in": a `Worker{Store: …, Embedder: …, Model: …}` whose zero value panics is a constructor with the checks removed. When fields are required, take them as parameters, of a constructor or, better, of the function that uses them.

**`new`, `make` and literals** `[eg #allocation_make]` `[eg #composite_literals]`. `make` is only for slices, maps and channels. A nil slice works with `len`, `append` and `range`; a nil map can be read but not written. A composite literal with field names is the constructor for most types, and returning its address is fine.

**Slices and maps are references to shared data** `[eg #slices]` `[eg #maps]`. A function that receives a slice can change its elements, which is why `Read(p []byte)` needs no pointer. `append` may reallocate, so always use its result: `s = append(s, x)` `[eg #append]`. Use comma-ok to tell a missing key from a zero value: `v, ok := m[k]`. A `map[K]bool` (or `map[K]struct{}`) is a set.

**Parameters in, results out** `[eg #multiple-returns]` `[house]`. Go has multiple results, so a function returns `(n int, err error)` or `(value, nextPos int)`, not a result struct. Named results document which value is which `[eg #named-results]`. Pass inputs as parameters. Don't wrap them in an `Input` or `Request` struct (a command object) unless:

- the set of options is large and most are optional, which makes it an options struct (see [Construction](#construction-and-wiring));
- the struct is stored, queued or sent somewhere, so it is data in its own right;
- it is a wire format (JSON body, RPC message).

A struct carrying a store, an embedder and five arguments into one call is a parameter list without the compiler's completeness check ([shapes.md](shapes.md#command-objects)).

**One type per concept** `[house]`. `UserEntity`, `UserModel` and `UserDTO` plus a mapper between three identical structs is work with no payoff. A separate type is right where an *external* contract differs from your type, such as a third-party API body or a public JSON schema you must keep stable, with a plain conversion function. A request/result pair for every in-process call is not an external contract.

**Domain types don't know about storage** `[house]`. A package that defines what a tree, an order or a user *is* does not contain JSON column encoders, row scanners, SQL write plans or vector packing for a database. Those belong in the storage package that needs them, next to the SQL. If two storage packages share them, that is a sign they are one package with a dialect inside (above). See [shapes.md](shapes.md#domain-package-with-database-plumbing).

**Enums** `[eg #constants]` `[house]`. A named type plus `iota` constants; give it a `String` method so it prints well everywhere (`time.Month`, `fs.FileMode`). Use a string type when the value is persisted or crosses a wire, or implement `TextMarshaler`. Behaviour that differs per value goes in a `switch` inside the type's methods, not in one type per value.

**Money** is integer minor units, never `float64` `[house]`.

**Export plain data** `[eg #Getters]` `[house]`. A field with no invariant to protect is exported, not wrapped in `Timeout()`/`SetTimeout()`. Keep it unexported when access could break an invariant, is computed, or needs a lock.

## Packages

**Default: a package is named for what it provides, and holds one subject.** Do not split a subject by layer. `[house]`, building on `[crc #package-names]` `[g #package-names]` `[doc: go.dev/blog/package-names]`

Layered layouts (`controller/`, `service/`, `repository/`, `model/`) and their hexagonal variant (`domain/`, `ports/`, `adapters/`) spread one feature across four packages, so none of it can be unexported and every change touches every directory. Name packages for things: `user`, `sqlite`, `embed`.

- **Package names.** Short, lower case, one word, a noun for what is inside. "Avoid meaningless package names like util, common, misc, api, types, and interfaces" `[crc #package-names]`; also `model`, `helper` `[g #package-names]`. "If you cannot come up with a package name that's a meaningful prefix for the package's contents, the package abstraction boundary may be wrong" `[doc: go.dev/blog/package-names]`.
- **The package name is part of every name** `[eg #package-names]`: `bufio.Reader`, not `BufReader`; `ring.New`, not `NewRing`; `http.Server`, not `HTTPServer`.
- **Start with fewer packages** `[house]`. Splitting later is cheap; merging after other code depends on the split is not. A package earns a separate existence when someone wants to import its API on its own, or when the rest of the code should not carry its dependencies. Code that runs one step of one program (`growth`, `retrieval`, `worker`) is rarely a package boundary.
- **An import cycle is a design signal** `[house]`. Usually two packages are one, or a type sits on the wrong side. Breaking it with an interface silences the compiler without fixing the design `[bp #avoiding-circular-dependencies]`.
- **File size.** "There is no 'one type, one file' convention" `[bp #package-size]`.
- **Layout** `[doc: go.dev/doc/modules/layout]`: `cmd/<name>/` for several commands, `internal/` for non-API code; `pkg/` and `src/` say nothing.

## Construction and wiring

**Options.** Take the first that fits `[bp #option-structure]` `[bp #variadic-options]`:

1. **Parameters**, when there are a few and all are required: `semaphore.NewWeighted(n)`.
2. **A struct literal** of the type itself, when its zero value is useful: `&http.Server{…}`.
3. **An options struct**, nil or zero meaning defaults: `bolt.Open(path, 0o600, &bolt.Options{Timeout: time.Second})`. Never put a `context.Context` in it.
4. **Variadic functional options**, when most callers set nothing and the set is large or user-extensible.

A constructor with an error result returns an error for bad options rather than panicking. Builder chains rarely earn their place; struct literals do the job `[house]`.

**Wire in `main`, in a few direct calls** `[house]`.

```go
func run(ctx context.Context, args []string, stdout io.Writer) error {
	ctx, stop := signal.NotifyContext(ctx, os.Interrupt, syscall.SIGTERM)
	defer stop()
	cfg, err := parseFlags(args)
	if err != nil {
		return err
	}
	db, err := sqlite.Open(cfg.DB)
	if err != nil {
		return err
	}
	defer db.Close()
	srv := &http.Server{Addr: cfg.Addr, Handler: web.Handler(db), ReadHeaderTimeout: 5 * time.Second}
	return serve(ctx, srv) // see concurrency.md for Serve + Shutdown
}
```

`main` calls `run` and exits non-zero on error. Parse flags in `main`/`run`, before loading any config file, and pass values down; libraries don't read flags or the environment `[g #flags]`. If wiring grows into dozens of lines constructing objects that each take other objects, the problem is the objects ([Dependencies](#dependencies)), not the lack of a DI container. Containers (fx, dig, wire) hide the graph that `main` should show.

**Global state** `[bp #global-state]`. "Libraries should not force their clients to use APIs that rely on global state." Constants, sentinel errors, compiled regexps and immutable tables are fine. `init` is for initialisation that cannot be written as a declaration `[eg #init]`; it does no I/O. A plugin registry (`database/sql` drivers, `image` formats) is the exception, and the blank import that triggers registration belongs in `main` or tests `[crc #import-blank]`.

**Test hooks** `[house]`, building on `[g #interfaces]` ("Do not define back doors … solely for testing"). Prefer, in order: pass the value as an argument (`limiter.Allow(id, now)`); test through the real implementation (synctest for time, a temp dir for files); and only then an unexported function field. A struct full of `newID func() string` and `now func() time.Time` fields set by tests is the same port pattern in miniature.

## Generics, iterators and loops

**Default: write concrete code. Reach for a type parameter only when you are about to write the same body again for another type.** `[g #generics]`

- If the code only calls methods, an interface parameter says it more simply than a type parameter: `func Copy(dst io.Writer, src io.Reader)`. Type parameters fit containers and functions over slices and maps of anything.
- Constraints: `comparable`, `cmp.Ordered`, or a small union. No constraint hierarchies.
- A generic repository (`Repository[T, ID]` with `FindByID`/`Save`) is the translated pattern to watch for. Each entity's queries differ, so the instantiations share only signatures.

**Keep loops as loops** `[house]`. A loop can `break`, return an error from the middle, and shows its cost. The `slices` and `maps` packages deliberately have no `Map` or `Filter`. Use helpers that name one whole operation (`slices.Contains`, `slices.Sort`, `maps.Clone`, `min`, `max`); callback helpers (`slices.IndexFunc`) are a judgment call. Write `for k := range m`, not `range maps.Keys(m)`. A tagless `switch` is the idiomatic if-else chain; there is no fallthrough by default, and cases can list several values `[eg #switch]`. Use `if v, err := f(); err != nil` to keep a variable's scope to its check `[eg #if]`.

**Iterators** (`iter.Seq`, Go ≥ 1.23) fit sequences that are lazy, large, unbounded or stopped early: rows from a cursor, pages from an API. A container's main iterator is a method named `All` `[doc: iter]`. Small data already in memory is a slice.

## Comments and exported API

- Doc comments on every exported name, full sentences beginning with the name `[crc #doc-comments]` `[g #doc-comments]`. Syntax: [go.dev/doc/comment](https://go.dev/doc/comment).
- Explain why: invariants, contracts, concurrency safety when it differs from the default, cleanup obligations, and which errors can be returned `[bp #documentation-conventions]`. Examples: errgroup's comment on panics, pebble's `REQUIRES:`.
- An exported identifier is a promise `[house]`: `%w` makes the wrapped error part of the contract ([errors.md](errors.md#wrapping)), exported fields can't later be locked. Inside `internal/` the promise is only to your own module, so don't build API ceremony there.
