# Design

Each default here has a reason and the cases where **the other choice is right**. [shapes.md](shapes.md) shows the common wrong turns side by side. Mechanical naming rules live in [conventions.md](conventions.md).

## Types and methods

**Default: model the thing the caller works with as a type, and make operations its methods.** `[eg #methods]` `[house]`

```go
err = db.Update(func(tx *bolt.Tx) error {        // *bolt.DB → *bolt.Tx
	b, err := tx.CreateBucketIfNotExists([]byte("users"))
	if err != nil {
		return err
	}
	return b.Put([]byte(id), data)               // → *bolt.Bucket
})

tx, err := db.BeginTx(ctx, nil)                   // *sql.DB → *sql.Tx
rows, err := tx.QueryContext(ctx, q, args...)     // → *sql.Rows
```

Each step returns the next thing you work with, and it carries its own scope: `Bucket.Put` takes no bucket name, `Tx.QueryContext` no transaction ID (`_refs/etcd-io_bbolt/tx.go`, `bucket.go`; `database/sql/sql.go`). When the same identifier is the first parameter of most functions in a package (`Reserve(ctx, warehouse, sku, n)`), it wants to be a type:

```go
wh, err := db.Warehouse("east") // validates the name; no I/O
err = wh.Reserve(ctx, sku, n)
```

The name is checked once, in the constructor, and code holding one `*Warehouse` cannot reach another by passing the wrong string.

**Methods go on any named type except pointers and interfaces** `[eg #pointers_vs_values]` `[eg #interface_methods]`: `time.Duration` (int64), `http.Header` (map), `sort.IntSlice` (slice), `http.HandlerFunc` (func), `fs.FileMode` (uint32). Put methods on `type Set map[string]bool`, not on a one-field struct around the map `[doc: go.dev/blog/package-names]`.

**Pointer or value receiver** `[eg #pointers_vs_values]` `[crc #receiver-type]`. Pointer methods are only in the pointer's method set, so with `func (p *ByteSlice) Write(...)` only `*ByteSlice` is an `io.Writer`: `fmt.Fprintf(&b, …)`. Use a pointer when the method mutates, the struct holds a mutex, or it is large; "if in doubt, use a pointer". Don't mix kinds on one type, and never copy a value whose methods are on `*T` `[crc #copying]`.

## Interfaces

**Default: an interface names a behaviour that several types share, and it should be as small as it can be.** `[g #interfaces]` `[prov]`

"Interfaces in Go provide a way to specify the behavior of an object: if something can do this, then it can be used here." "Interfaces with only one or two methods are common" `[eg #interfaces]`. "The bigger the interface, the weaker the abstraction" `[prov]`: `io.Reader` is satisfied by files, connections, buffers, decompressors and HTTP bodies because it asks for one method.

**Use the standard interfaces first.** If the behaviour already has a name, implement that:

| Behaviour | Interface | Accepted by |
|---|---|---|
| bytes in or out | `io.Reader`, `io.Writer`, `io.Closer`, `io.WriterTo` | `io.Copy`, `bufio`, `gzip`, `json.NewDecoder`, `fmt.Fprintf` |
| prints itself | `fmt.Stringer` | every `%v` and `%s` |
| has a text form | `encoding.TextMarshaler`/`TextUnmarshaler` | JSON keys and strings, `flag.TextVar`, `slog` |
| is a column value | `sql.Scanner`, `driver.Valuer` | `Rows.Scan`, query arguments |
| serves HTTP | `http.Handler` | `ServeMux`, middleware, `httptest` |
| is a file system | `fs.FS` | `http.FileServerFS`, `template.ParseFS`, `fstest.TestFS` |
| failed | `error` | everything |

One type satisfies many: `bytes.Buffer` is a `Reader`, `Writer`, `ReaderFrom`, `WriterTo` and `Stringer` (`bytes/buffer.go`). Names are `-er` nouns, and `Read`, `Write`, `Close`, `String` keep their canonical signatures `[eg #interface-names]`.

**Compose by embedding** `[eg #embedding]`. `io.ReadWriter` is `Reader` plus `Writer`. Embedding structs promotes their methods, so `bufio.ReadWriter{*Reader; *Writer}` satisfies all three io interfaces with no forwarding code (`bufio/bufio.go`). The receiver of a promoted method is still the inner value: there is no override and no template method.

**Adapt functions with a method on a func type** `[eg #interface_methods]`: `type HandlerFunc func(ResponseWriter, *Request)` with `func (f HandlerFunc) ServeHTTP(w, r) { f(w, r) }`. **Borrow a method set by conversion** `[eg #conversions]`: `sort.IntSlice(s).Sort()`; inside `String`, convert to the underlying type before `Sprintf` or it recurses `[eg #printing]`.

**Upgrade through optional interfaces** `[eg #interface_conversions]`. Accept the small interface; assert for a richer one. `io.Copy` uses `WriterTo`/`ReaderFrom` when present (`io/io.go`); `database/sql` checks driver connections for `QueryerContext` (`sql.go`, `queryDC`); raft checks a `LogStore` for `MonotonicLogStore` (`_refs/hashicorp_raft/raft.go`). Use comma-ok unless failure is a bug.

**Returning interfaces.** "Return concrete types" `[crc #interfaces]` `[g #interfaces]`: `bufio.NewReader` returns `*bufio.Reader`. Effective Go's exception: when "a type exists only to implement an interface" the constructor returns the interface `[eg #generality]`: `crc32.NewIEEE` returns `hash.Hash32`, `cipher.NewCTR` returns `cipher.Stream`. Read it narrowly: the interface already exists and the implementation adds nothing, which is rare for your own code `[house]`. Also return an interface for `error`, for run-time choice (`net.Dial`), or when the concrete type's methods could break an invariant `[bp #designing-effective-interfaces]`.

### When to declare one

**Declare an interface when different types are used interchangeably by the same code, today** `[bp #avoid-unnecessary-interfaces]` `[crc #interfaces]`: a protocol others implement (`io.Writer`, `age.Recipient`); one function over several of your types (Google's `json.Encoder`/`gob.Encoder` example); a library plug-in point, asking only for the mechanism (age's one-method `Recipient` and `Identity`).

Not reasons: "this package depends on that one" (import it); "we might swap the database" (add the interface that day; satisfaction is implicit `[crc #interfaces]`); "so I can mock it" ([testing.md](testing.md#dependencies); "do not define interfaces … 'for mocking'" `[crc #interfaces]`); "it's a service / repository" `[g #interfaces]`.

**More than three methods is a warning sign** `[house]`. Either it mirrors one concrete type (delete it), it bundles behaviours that should be separate, or it is the one shared interface of two real implementations (below), which earns a `nolint` saying so. Conformance checks (`var _ I = (*T)(nil)`) are for the rare case nothing else would catch: "Don't do this for every type" `[eg #blank_implements]`.

## Dependencies

**Default: depend on concrete types; pass a function value for one operation.** `[house]`, following `[bp #avoid-unnecessary-interfaces]`

```go
// Quote prices the parcel with the carrier's rate table.
func Quote(ctx context.Context, c *rates.Client, p Parcel) (cents int64, err error)
```

Go-to-definition lands on the code that runs and no method is declared twice. For one operation, take a func: `bolt.DB.Update(fn func(*Tx) error)`.

**Two real implementations** (SQLite and Postgres, in-memory and on-disk). In order:

1. **Small difference: one concrete type with the difference inside.** `database/sql` is one `*sql.DB` over every database, with the variation in a `driver.Driver` callers never touch; Google cites it: "a single concrete DB type instead of forcing an interface to handle types like MySQLDB and OracleDB" `[bp #designing-effective-interfaces]`.
2. **Differences throughout** (locking, queries, encodings): **one shared interface, declared once**, on the handle type, grouped by resource, not by consumer, even if large. raft's `LogStore` (6 methods) and `StableStore` (4) are declared once in package `raft`, implemented in the repo by `InmemStore` and the caching wrapper `LogCache` and outside it by raft-boltdb, and taken by `NewRaft` (`_refs/hashicorp_raft/log.go`, `stable.go`, `api.go`). The producer may export it "to prevent interface redefinition bloat" `[g #interfaces]`, the case of many packages "each defining an identical" interface `[bp #interface-ownership-and-visibility]`. One contract test suite runs against every implementation. Worked example: [shapes.md](shapes.md#two-backends).
3. **Never: a port per consumer.** Each package declaring a `Store` with the methods it calls, and a fourth embedding three of those, is ports and adapters: every method redeclared, ports drifting apart, and no abstraction ([shapes.md](shapes.md#ports-per-package)).

**Don't build forwarding structs** `[house]`. A struct whose fields are its dependencies and whose methods each forward one call to them is a hand-written DI container; write functions that take what they use. A type earns its place by state its methods maintain.

**When the other choice is right.** A library extension point (`http.RoundTripper`, `slog.Handler`) is an interface because users write implementations. A remote system tests cannot reach, even through `httptest`, may sit behind one small interface ([testing.md](testing.md#dependencies)).

## Data

**Make the zero value useful** `[eg #allocation_new]` `[prov]`: `bytes.Buffer`, `sync.Mutex`, `errgroup.Group` and structs built from them need no setup. Exported fields are for options whose zero value has documented behaviour: nil means off or a default. What the type cannot work without is a parameter of its constructor or of the function that uses it `[house]`. (`tls.Config.Time`: "If Time is nil, TLS uses time.Now".) If a required value must stay a field, misuse returns an error on first use and never dereferences nil: `httputil.ReverseProxy` reports "must have exactly one of Director or Rewrite set", `exec.Cmd.Start` returns "exec: no command" (`net/http/httputil/reverseproxy.go`, `os/exec/exec.go`).

**Typed nil** `[doc: go.dev/doc/faq#nil_error]`. An interface field assigned a nil `*T` is not `== nil`, so a "nil means default" check sees a value and calls a method on a nil pointer. Make optional hooks func-typed (`Time func() time.Time`), or never assign a typed nil to an interface.

**`make`, literals, slices, maps** `[eg #allocation_make]` `[eg #composite_literals]` `[eg #slices]` `[eg #maps]`. `make` is only for slices, maps and channels. A nil slice works with `len`, `append`, `range`; a nil map reads but does not write. Slices share their array, so `Read(p []byte)` needs no pointer, and `append`'s result must be used `[eg #append]`. Comma-ok tells a missing key from a zero value.

**Parameters in, results out** `[eg #multiple-returns]` `[eg #named-results]`. Return `(value, nextPos int)`, not a result struct; named results document which is which. **Don't put dependencies in an argument struct** `[house]`: `checkout.Input{Store, Rates, Warehouse, SKU, Qty}` hides from the call site what the function uses and compiles with any field missing. A struct of plain arguments is fine when the list is long or adjacent parameters share a type `[bp #function-argument-lists]`, or when the value is data (stored, queued, sent on a channel or a wire). `http.Client.Do(req)` is both: the client is the receiver, the request is data.

**One type per concept** `[house]`. No `UserEntity`/`UserModel`/`UserDTO` with mappers. A separate type is right where an external contract differs (a third-party body, a public JSON schema), with a plain conversion function.

**Domain types don't know about storage** `[house]`. Column encoders, row scanners and write plans live unexported next to the SQL that uses them ([shapes.md](shapes.md#domain-package-with-database-plumbing)).

**Enums** `[eg #constants]`. A named type, `iota` constants and a `String` method (`time.Month`, `fs.FileMode`); a string type or `TextMarshaler` when persisted. **Money** is integer minor units `[house]`.

**Export plain data** `[eg #Getters]`. A field with no invariant is exported, not wrapped in `Timeout()`/`SetTimeout()`. Unexport it when access could break an invariant, is computed, or needs a lock.

## Packages

**Default: a package is named for what it provides and holds one subject; do not split a subject by layer.** `[house]`, building on `[crc #package-names]` `[g #package-names]` `[doc: go.dev/blog/package-names]`

`controller/`, `service/`, `repository/`, `model/` and their hexagonal variant `domain/`, `ports/`, `adapters/` spread one feature over four packages, so nothing can be unexported and every change touches every directory.

- Short, lower case, a noun for what is inside. Not `util`, `common`, `misc`, `api`, `types`, `interfaces` `[crc #package-names]`, `model`, `helper` `[g #package-names]`. "If you cannot come up with a package name that's a meaningful prefix for the package's contents, the package abstraction boundary may be wrong" `[doc: go.dev/blog/package-names]`.
- The package name is part of every name: `bufio.Reader`, `ring.New`, `http.Server` `[eg #package-names]`.
- **Start with fewer packages** `[house]`. A package earns its existence when someone imports its API on its own, or when the rest should not carry its dependencies.
- **An import cycle is a design signal** `[house]`. Usually two packages are one or a type is on the wrong side; an interface that breaks the cycle hides that. Google lists breaking cycles as a use for interfaces; see [sources.md](sources.md#where-we-differ).
- No "one type, one file" `[bp #package-size]`. `cmd/<name>/`, `internal/`; no `pkg/` `[doc: go.dev/doc/modules/layout]`.

**When the other choice is right.** A layer word is fine when it is the domain's own word: a package implementing a gRPC service may call its type `Service`.

## Construction and wiring

**Options**, first that fits `[bp #option-structure]` `[bp #variadic-options]`: parameters when few and required (`semaphore.NewWeighted(n)`); a literal of the type when its zero value works (`&http.Server{…}`); an options struct, nil meaning defaults (`bolt.Open(path, 0o600, &bolt.Options{…})`), never holding a ctx; functional options when most callers set nothing. Bad options return an error, not a panic. Builder chains rarely earn their place `[house]`; **the other choice is right** for ordered accumulation (`strings.Builder`).

**Wire in `main`, in a few direct calls** `[house]`:

```go
func run(ctx context.Context, args []string, stdout io.Writer) error {
	ctx, stop := signal.NotifyContext(ctx, os.Interrupt, syscall.SIGTERM)
	defer stop()
	cfg, err := parseFlags(args)
	if err != nil {
		return err
	}
	db, err := stock.Open(cfg.DB)
	if err != nil {
		return err
	}
	defer db.Close()
	srv := &http.Server{Addr: cfg.Addr, Handler: web.Handler(db), ReadHeaderTimeout: 5 * time.Second}
	return serve(ctx, srv) // concurrency.md
}
```

Parse flags in `run`, before any config file, and pass values down `[g #flags]`. If wiring grows into objects that take objects, fix the objects. DI containers (fx, dig, wire) hide the graph; **the other choice is right** for very large programs with hundreds of components, where generated wiring may pay off.

**Global state** `[bp #global-state]`: libraries don't force it on clients. Constants, sentinels, compiled regexps are fine. `init` is for what a declaration cannot express `[eg #init]` and does no I/O `[house]`. Plugin registries (`database/sql` drivers) are the exception; their blank import goes in `main` or tests `[crc #import-blank]`.

**Test hooks** `[house]`, from `[g #interfaces]` ("Do not define back doors … solely for testing"). Prefer an argument (`limiter.Allow(id, now)`), then an unexported field set by same-package tests. **The other choice is right** when callers also need the knob: an exported field whose nil or zero value means the default is normal API (`tls.Config.Time`, `x509.VerifyOptions.CurrentTime`).

## Generics, iterators and loops

**Default: concrete code; a type parameter only when you are about to write the same body for another type.** `[g #generics]` If the code only calls methods, an interface parameter is simpler (`io.Copy(dst io.Writer, src io.Reader)`). Constraints: `comparable`, `cmp.Ordered`, small unions. Watch for `Repository[T, ID]`: each entity's queries differ.

**Keep loops as loops** `[house]`. A loop can `break`, return an error mid-way, and shows its cost; `slices` and `maps` deliberately have no `Map`/`Filter`. Use helpers that name a whole operation (`slices.Contains`, `maps.Clone`, `min`). Write `for k := range m`. A tagless `switch` replaces an if-else chain `[eg #switch]`.

**Iterators** (`iter.Seq`, Go ≥ 1.23) fit lazy, large or early-stopped sequences such as cursor rows; a container's main one is `All` `[doc: iter]`. Small in-memory data is a slice.

## Comments

- Doc comments on every exported name, full sentences starting with the name `[crc #doc-comments]` `[g #doc-comments]`.
- Explain why: invariants, concurrency safety when not the default, cleanup obligations, returned errors `[bp #documentation-conventions]`.
- `%w` makes a wrapped error part of your contract ([errors.md](errors.md#wrapping)). Inside `internal/` the API promise is only to your module; don't build ceremony there `[house]`.
