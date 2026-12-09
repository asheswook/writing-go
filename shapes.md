# Shapes to avoid

Each of these compiles, passes the linters, and reads as "clean architecture" to someone from Java or C#. The fix is usually to delete something. The "after" code compiles and passes `go vet` in a scratch module, with bodies filled in where only signatures are shown.

The running example is an inventory service: stock lives in warehouses, kept in a database, with a carrier's rate API for shipping quotes.

## Ports per package

**Before**: each package that uses the stock database declares the slice of it that it calls.

```go
package picking

type StockStore interface {
	Levels(ctx context.Context, warehouse string, skus []string) (map[string]int, error)
	Reserve(ctx context.Context, warehouse, sku string, n int) error
}
type RateClient interface {
	Quote(ctx context.Context, p Parcel) (int64, error)
}
```

```go
package restock

type StockStore interface { // overlaps picking.StockStore, drifts from it
	Levels(ctx context.Context, warehouse string, skus []string) (map[string]int, error)
	Receive(ctx context.Context, warehouse, sku string, n int) error
}
```

**After**: with one database, take its type.

```go
package picking

// Pick reserves the order's lines in wh and returns the shipping price.
func Pick(ctx context.Context, wh *stock.Warehouse, rc *rates.Client, o Order) (cents int64, err error)
```

Here `stock` is the one store package. Tests use a real `stock.DB` in `t.TempDir()` and an `httptest` server behind `rates.Client`. With two databases, see the next section: one interface, declared once.

## Two backends

When two implementations really differ throughout (a SQLite store for single machines, Postgres for the service, with different locking and queries), declare **one** interface for the handle, once, in the package that owns the concept, grouped by the resource it represents, not by who calls it. This is raft's shape: `LogStore` and `StableStore` are declared once in package `raft`, every caller takes them, and `InmemStore`, `LogCache` and raft-boltdb implement them (`_refs/hashicorp_raft/log.go`, `stable.go`, `inmem_store.go`, `log_cache.go`).

```go
// LogStore is used to provide an interface for storing
// and retrieving logs in a durable fashion.
type LogStore interface {
	FirstIndex() (uint64, error)
	LastIndex() (uint64, error)
	GetLog(index uint64, log *Log) error
	StoreLog(log *Log) error
	StoreLogs(logs []*Log) error
	DeleteRange(min, max uint64) error
}

func NewRaft(conf *Config, fsm FSM, logs LogStore, stable StableStore, snaps SnapshotStore, trans Transport) (*Raft, error)
```

For the inventory service:

```go
package inventory

// Warehouse is one warehouse's stock. *sqlite.Warehouse and
// *postgres.Warehouse implement it; inventorytest.Run checks both.
//
//nolint:interfacebloat // the one shared interface of two real backends
type Warehouse interface {
	Levels(ctx context.Context, skus []string) (map[string]int, error)
	Reserve(ctx context.Context, sku string, n int) error
	Receive(ctx context.Context, sku string, n int) error
	Release(ctx context.Context, sku string, n int) error
}
```

Each store's `(*DB).Warehouse` still returns its own concrete `*Warehouse`. When `main` opens one warehouse at start-up, it passes that handle down. When handles are opened per request, a parent `inventory.Store` interface over those methods does not compile, because Go has no covariant returns. Two options work: pass a func value from `main`, `open func(name string) (inventory.Warehouse, error)`, whose body returns an explicit `nil, err` on failure (returning the store's nil `*Warehouse` yields a non-nil interface); or let the stores' `Warehouse` methods return the interface, as `driver.Conn.Begin` returns `driver.Tx`, with a `//nolint:ireturn` that says so. `picking.Pick` takes an `inventory.Warehouse`; so does `restock`. Nobody redeclares it. A capability only one backend has is an optional interface checked with comma-ok, as raft does with `MonotonicLogStore`. If the backends turn out to differ only in SQL text, fold them into one concrete type with a dialect inside, as `database/sql` does ([design.md](design.md#dependencies)).

## Composite port interfaces

**Before**

```go
package fulfil

//nolint:interfacebloat // picking + restock + the queue
type Store interface {
	picking.StockStore
	restock.StockStore
	NextOrder(ctx context.Context, warehouse string) (Order, bool, error)
	Shipped(ctx context.Context, warehouse, orderID string) error
}
```

**After**: take the handle (here the shared interface of the two-backend case) and the queue's own type.

```go
// Run ships queued orders from wh until ctx is done.
func Run(ctx context.Context, wh inventory.Warehouse, q *orders.Queue, rc *rates.Client) error
```

Interface embedding is for unions of behaviours (`io.ReadWriter`). A union of three packages' method lists is a copy of one concrete method set, maintained by hand; the `nolint` reason ("picking + restock + the queue") names consumers, not a resource.

## Identifier as first parameter

**Before**

```go
func (db *DB) Levels(ctx context.Context, warehouse string, skus []string) (map[string]int, error)
func (db *DB) Reserve(ctx context.Context, warehouse, sku string, n int) error
func (db *DB) Receive(ctx context.Context, warehouse, sku string, n int) error
// … twenty more, each starting with warehouse string
```

**After**

```go
// Warehouse returns a handle on the named warehouse. It checks the name; it does no I/O.
func (db *DB) Warehouse(name string) (*Warehouse, error)

func (w *Warehouse) Levels(ctx context.Context, skus []string) (map[string]int, error)
func (w *Warehouse) Reserve(ctx context.Context, sku string, n int) error
```

The bbolt and `database/sql` shape (`DB → Tx → Bucket`, `DB → Tx → Rows`). The name is validated once, and code given one warehouse cannot touch another.

## Dependencies in an argument struct

**Before**

```go
type Input struct {
	Stock     StockStore
	Rates     RateClient
	Warehouse string
	Order     Order
}

func Run(ctx context.Context, in Input) (Output, error)
```

**After**

```go
func Pick(ctx context.Context, wh *stock.Warehouse, rc *rates.Client, o Order) (cents int64, err error)
```

Dependencies are parameters (or the receiver), so the call site shows them and the compiler rejects a missing one. `Order` stays a struct: it is data. A struct of plain arguments is also fine when there are many or adjacent ones share a type ([design.md](design.md#data)).

## Domain package with database plumbing

**Before**

```go
package inventory

type Item struct{ SKU, Name string; Dims [3]int }

func DimsColumn(d [3]int) (string, error)          // encode for a TEXT column
func ScanItem(row interface{ Scan(...any) error }) (Item, error)
func UpsertPlan(before, after []Item) []string      // which rows to write
```

**After**

```go
package inventory

type Item struct{ SKU, Name string; Dims [3]int }

// Volume returns the item's volume in cubic millimetres.
func (it Item) Volume() int { return it.Dims[0] * it.Dims[1] * it.Dims[2] }
```

Column encodings, scanners and write plans go unexported in each store package, next to their SQL. If both stores must encode identically, put the shared encoding in a small package both import, named for what it encodes (`invcodec`), not in the domain package. A pure-data encoding may instead be a method on the domain type (`Item.MarshalText`).

## Forwarding structs

**Before**

```go
type Service struct {
	Stock StockStore
	Rates RateClient
}

func (s *Service) Pick(ctx context.Context, wh string, o Order) (int64, error) {
	return picking.Run(ctx, picking.Input{Stock: s.Stock, Rates: s.Rates, Warehouse: wh, Order: o})
}
```

**After**

```go
func handlePick(db *stock.DB, rc *rates.Client) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		wh, err := db.Warehouse(r.PathValue("wh"))
		if err != nil {
			http.Error(w, err.Error(), http.StatusNotFound)
			return
		}
		// decode the order, then picking.Pick(r.Context(), wh, rc, o)
	}
}
```

A type earns its place by state its methods maintain. A struct of dependencies whose methods forward one call each is a DI container written by hand.

## Layers as packages

```
before                              after
internal/domain/    item.go         internal/inventory/  item.go        types and rules
internal/ports/     stock.go        internal/stock/      stock.go       *DB, *Warehouse
internal/app/       pick_service.go internal/rates/      client.go      *Client
internal/adapters/  sqlite/ rates/  internal/picking/    pick.go        Pick
```

With two backends, `stock` becomes `sqlite` and `postgres`, and `inventory` gains the one `Warehouse` interface. Packages are named for what they provide; `ports` and `adapters` name slots in a diagram.
