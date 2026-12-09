# Shapes to avoid

Each of these compiles, passes the linters, and reads as "clean architecture" to someone from Java or C#. Each costs declarations, indirection and drift, and buys nothing a Go reader values. The fix is usually to delete something. The "after" code compiles and passes `go vet` in a scratch module, with bodies filled in where only a signature is shown here.

The running example is a notes service: notes live in a workspace, stored in SQLite, with an embedding client for search.

## Ports per package

Every package that uses the store declares its own interface listing the methods it calls, and a test fake for it.

**Before**

```go
package search

type Store interface {
	Snapshot(ctx context.Context, workspace string) (note.Snapshot, error)
	Nearest(ctx context.Context, workspace string, v []float32, k int) ([]note.Hit, error)
}

type Embedder interface {
	Embed(ctx context.Context, texts []string) ([][]float32, error)
}
```

```go
package index

type Store interface {
	ReadNotes(ctx context.Context, workspace string, ids []string) ([]note.Note, error)
	SetVectors(ctx context.Context, workspace string, vs []note.Vector) error
}

type Embedder interface { // the same interface, declared again
	Embed(ctx context.Context, texts []string) ([][]float32, error)
}
```

**After**

```go
package search

// Search returns the k notes nearest to q.
func Search(ctx context.Context, ws *sqlite.Workspace, emb *embed.Client, q string, k int) ([]note.Hit, error)
```

The concrete types are the dependency. There is one declaration of each method, go-to-definition finds the code, and tests use a real `sqlite.Workspace` in `t.TempDir()` and an `httptest` server behind `embed.Client`. If a second store implementation appears, see [design.md](design.md#dependencies): put the difference inside one `Store`, or declare one small interface where the choice is made.

## Composite port interfaces

A package that drives the others embeds their ports to form a bigger one, then adds its own methods.

**Before**

```go
package worker

//nolint:interfacebloat // index.Store + search.Store + queue methods
type Store interface {
	index.Store
	search.Store
	Claim(ctx context.Context, workspace string) (Job, bool, error)
	Finish(ctx context.Context, workspace, job string) error
	Fail(ctx context.Context, workspace, job, msg string) error
}
```

**After**

```go
package worker

// Run processes ws's queue until ctx is done.
func Run(ctx context.Context, ws *sqlite.Workspace, emb *embed.Client) error
```

Interface embedding is for unions of *behaviours* (`io.ReadWriter` is "can read and can write"). A union of three packages' method lists is a copy of one concrete type's method set, maintained by hand. The `nolint` comment is the tell.

## Identifier as first parameter

**Before**

```go
func (s *Store) Snapshot(ctx context.Context, workspace string) (Snapshot, error)
func (s *Store) Notes(ctx context.Context, workspace string, ids []string) ([]Note, error)
func (s *Store) Forget(ctx context.Context, workspace string, ids []string) error
func (s *Store) Claim(ctx context.Context, workspace string) (Job, bool, error)
// … 20 more, each starting with workspace string
```

**After**

```go
// Workspace returns a handle for the named workspace. It does no I/O.
func (s *Store) Workspace(name string) *Workspace { return &Workspace{s: s, name: name} }

func (w *Workspace) Snapshot(ctx context.Context) (Snapshot, error)
func (w *Workspace) Notes(ctx context.Context, ids []string) ([]Note, error)
func (w *Workspace) Forget(ctx context.Context, ids []string) error
```

This is the bbolt and `database/sql` shape: `DB → Tx → Bucket`, `DB → Tx → Rows`. The handle carries the scope, so callers can't pass the wrong workspace to one call in a sequence, and a function that should only touch one workspace receives only that handle. When the scope also needs a transaction, the handle can be `*Tx`-like: `store.Update(ctx, "acme", func(w *Workspace) error { … })`.

## Command objects

**Before**

```go
package index

type Input struct {
	Store     Store
	Embedder  Embedder
	Workspace string
	IDs       []string
	Memo      map[string]int
	Now       func() time.Time
}

func Run(ctx context.Context, in Input) (Output, error)
```

**After**

```go
// Index embeds and files the notes. It updates memo in place.
func Index(ctx context.Context, ws *sqlite.Workspace, emb *embed.Client, ids []string, memo map[string]int) (filed int, err error)
```

A long parameter list is visible and is checked by the compiler: forget an argument and it does not build. An `Input` struct with the same fields compiles with any field missing and hides from the call site what the function uses. If the list is long *because the function does too much*, split the function. Keep a struct when the values are really data: stored, queued, sent over a wire, or a set of mostly-optional options.

## Domain package with database plumbing

**Before**

```go
package note

type Note struct{ ID, Text string; Tags []string }

func JSONColumn(v any) (string, error)          // encode for a TEXT column
func PackVector(v []float64) ([]float32, error) // sqlite-vec blob layout
func PlanWrite(before, after Snapshot) Write    // which rows to upsert
```

**After**

```go
package note

type Note struct{ ID, Text string; Tags []string }

// Diff reports which notes changed between two snapshots.
func Diff(before, after Snapshot) []string
```

```go
package sqlite

func tagsColumn(tags []string) (string, error) { /* json.Marshal */ }
func packVector(v []float64) ([]byte, error)    { /* sqlite-vec layout */ }
```

The domain package describes notes and rules about notes. Column encodings, blob layouts and write plans belong next to the SQL that uses them, unexported. If Postgres needs the same helpers, the two stores share more than helpers: make one store with a dialect inside ([design.md](design.md#dependencies)).

## Service structs that only forward

**Before**

```go
type Service struct {
	Store    Store
	Embedder Embedder
	Log      *slog.Logger
}

func (s *Service) Search(ctx context.Context, ws, q string) ([]Hit, error) { return search.Run(ctx, search.Input{Store: s.Store, Embedder: s.Embedder, Workspace: ws, Query: q}) }
func (s *Service) Forget(ctx context.Context, ws string, ids []string) error { return s.Store.Forget(ctx, ws, ids) }
```

**After**

```go
func handleSearch(db *sqlite.Store, emb *embed.Client) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		hits, err := search.Search(r.Context(), db.Workspace(r.PathValue("ws")), emb, r.FormValue("q"), 10)
		// …
	}
}
```

A type earns its place by owning state its methods maintain. A struct of dependencies whose methods forward one call each is a hand-written DI container. Handlers can close over what they use; functions can take it as parameters.

## Layers as packages

**Before**

```
internal/
  domain/     note.go
  ports/      store.go embedder.go
  app/        index_service.go search_service.go
  adapters/   sqlite/ postgres/ openai/
```

**After**

```
internal/
  note/       note.go          the types and rules
  sqlite/     store.go         *Store, *Workspace
  embed/      client.go        *Client
  search/     search.go        Search
cmd/notesd/   main.go          wiring and HTTP
```

Packages are named for what they provide, and a reader can tell from an import what it gives them. `ports` and `adapters` describe a slot in a diagram.
