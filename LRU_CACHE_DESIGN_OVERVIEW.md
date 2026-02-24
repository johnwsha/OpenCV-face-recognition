# LRU Cache Design Overview — Python & Go

## Open Design Questions

Before diving into implementation, several decisions will significantly shape the design. These should be answered before writing production code:

1. **Concurrency model** — Should the cache be thread-safe (Python `threading` / Go goroutines)? If so, do we favor a global lock, a read-write lock, or sharded locks?
2. **Capacity metric** — Is the cache bounded by entry count, total memory footprint, or both?
3. **TTL (time-to-live)** — Should entries expire after a fixed duration independent of LRU eviction?
4. **Eviction callback** — Should the caller be notified (via callback/channel) when an entry is evicted?
5. **Type constraints** — In Go, should we use generics (`[K comparable, V any]`) or `any`/`interface{}`? In Python, should we enforce types via generics (`Cache[K, V]`) or keep it duck-typed?
6. **API surface** — Minimal (`Get`, `Put`) or extended (`Delete`, `Contains`, `Len`, `Clear`, `Keys`, `Peek`)?
7. **Persistence** — Pure in-memory, or should the cache support snapshotting/restoration?

The rest of this document assumes the most common backend use-case: **thread-safe, entry-count bounded, no TTL, generic types, extended API, in-memory only**. Adjustments for other choices are noted where relevant.

---

## Core Data Structure

An LRU cache requires O(1) `Get` and O(1) `Put` (insert + evict). The canonical approach combines two structures:

| Structure | Role |
|---|---|
| **Hash map** | O(1) key lookup, maps keys to linked-list nodes |
| **Doubly-linked list** | O(1) recency tracking; head = most recent, tail = least recent |

### Why a doubly-linked list?

- Moving a node to the head after access is O(1) when you already hold a pointer to it (which the hash map provides).
- Evicting the tail is O(1).
- A singly-linked list cannot do O(1) removal of an arbitrary node because you need the previous pointer.

---

## Python Implementation Strategy

### Option A: `collections.OrderedDict` (recommended for most cases)

Python's `OrderedDict` is implemented in C (CPython) and already maintains insertion order with O(1) `move_to_end`. This gives us an LRU cache in ~25 lines:

```python
from collections import OrderedDict
from threading import Lock
from typing import Generic, TypeVar, Optional

K = TypeVar("K")
V = TypeVar("V")


class LRUCache(Generic[K, V]):
    def __init__(self, capacity: int) -> None:
        if capacity <= 0:
            raise ValueError("capacity must be positive")
        self._capacity = capacity
        self._store: OrderedDict[K, V] = OrderedDict()
        self._lock = Lock()

    def get(self, key: K) -> Optional[V]:
        with self._lock:
            if key not in self._store:
                return None
            self._store.move_to_end(key)
            return self._store[key]

    def put(self, key: K, value: V) -> None:
        with self._lock:
            if key in self._store:
                self._store.move_to_end(key)
                self._store[key] = value
            else:
                if len(self._store) >= self._capacity:
                    self._store.popitem(last=False)  # evict LRU
                self._store[key] = value

    def delete(self, key: K) -> bool:
        with self._lock:
            if key in self._store:
                del self._store[key]
                return True
            return False

    def __len__(self) -> int:
        with self._lock:
            return len(self._store)
```

**Why this approach:**
- `OrderedDict` is battle-tested C code — faster than any pure-Python linked list.
- `move_to_end` and `popitem(last=False)` are the exact primitives LRU needs.
- `threading.Lock` makes it safe for multi-threaded access. For read-heavy workloads, a `RLock` or `ReadWriteLock` pattern could reduce contention, but Python's GIL already serializes CPU-bound work, so the simple `Lock` is usually sufficient.
- Type hints via `Generic[K, V]` give IDE support and static analysis without runtime overhead.

**Trade-offs:**
- Less control over memory layout compared to a hand-rolled linked list.
- If you need per-entry eviction callbacks or TTL, you'd wrap values in a small dataclass and layer that logic on top.

### Option B: Hand-rolled doubly-linked list

Only worth it if you need fine-grained control (custom eviction callbacks, per-node metadata, memory-mapped nodes, etc.). The structure would be:

```python
class _Node:
    __slots__ = ("key", "value", "prev", "next")
    def __init__(self, key, value):
        self.key = key
        self.value = value
        self.prev = None
        self.next = None
```

With sentinel head/tail nodes to eliminate edge-case checks in list manipulation. The hash map stores `key -> _Node`. I'd only recommend this path if `OrderedDict` doesn't meet a specific requirement.

### Note on `functools.lru_cache`

Python ships `functools.lru_cache` for memoizing pure functions. It is **not** a general-purpose key-value cache — it's tied to function call signatures and doesn't support manual `put` or `delete`. Useful for memoization, not for a backend cache layer.

---

## Go Implementation Strategy

Go does not have an `OrderedDict` equivalent in the standard library, so a hand-rolled approach is necessary. The standard library does provide `container/list` (a doubly-linked list), which we can leverage.

### Core design using generics + `container/list`

```go
package lrucache

import (
    "container/list"
    "sync"
)

type entry[K comparable, V any] struct {
    key   K
    value V
}

type LRUCache[K comparable, V any] struct {
    capacity int
    mu       sync.Mutex
    items    map[K]*list.Element
    order    *list.List
}

func New[K comparable, V any](capacity int) *LRUCache[K, V] {
    if capacity <= 0 {
        panic("capacity must be positive")
    }
    return &LRUCache[K, V]{
        capacity: capacity,
        items:    make(map[K]*list.Element, capacity),
        order:    list.NewList(),
    }
}

func (c *LRUCache[K, V]) Get(key K) (V, bool) {
    c.mu.Lock()
    defer c.mu.Unlock()

    if elem, ok := c.items[key]; ok {
        c.order.MoveToFront(elem)
        return elem.Value.(*entry[K, V]).value, true
    }
    var zero V
    return zero, false
}

func (c *LRUCache[K, V]) Put(key K, value V) {
    c.mu.Lock()
    defer c.mu.Unlock()

    if elem, ok := c.items[key]; ok {
        c.order.MoveToFront(elem)
        elem.Value.(*entry[K, V]).value = value
        return
    }

    if c.order.Len() >= c.capacity {
        tail := c.order.Back()
        c.order.Remove(tail)
        delete(c.items, tail.Value.(*entry[K, V]).key)
    }

    elem := c.order.PushFront(&entry[K, V]{key: key, value: value})
    c.items[key] = elem
}

func (c *LRUCache[K, V]) Delete(key K) bool {
    c.mu.Lock()
    defer c.mu.Unlock()

    if elem, ok := c.items[key]; ok {
        c.order.Remove(elem)
        delete(c.items, key)
        return true
    }
    return false
}

func (c *LRUCache[K, V]) Len() int {
    c.mu.Lock()
    defer c.mu.Unlock()
    return c.order.Len()
}
```

### Key design decisions

**`sync.Mutex` vs `sync.RWMutex`:**
At first glance, a `RWMutex` seems ideal — multiple readers, single writer. However, `Get` is **not** a read-only operation in an LRU cache: it mutates the linked list (moves the accessed node to the front). This means every `Get` requires a write lock anyway, making `RWMutex` no better than `Mutex` unless you add a `Peek` method that reads without promoting. I'd start with `sync.Mutex` for simplicity and only introduce `RWMutex` if profiling shows contention on a separate read-only path.

**`container/list` vs hand-rolled list:**
`container/list` uses `interface{}` internally (the `Value` field is `any`), which means a type assertion on every access. For a hot-path cache, this can show up in profiles. A hand-rolled intrusive linked list avoids this indirection and allocation:

```go
type node[K comparable, V any] struct {
    key        K
    value      V
    prev, next *node[K, V]
}
```

This is more code (~40 extra lines for `moveToFront`, `remove`, `pushFront`, `removeTail`) but eliminates the type assertion and reduces allocations. I'd recommend starting with `container/list` and only switching if benchmarks justify it.

**Generics (`[K comparable, V any]`):**
Go 1.18+ generics give compile-time type safety without the `interface{}` casting boilerplate. The `comparable` constraint on `K` is required because map keys must be comparable. This is the idiomatic modern Go approach.

---

## Concurrency: Deeper Considerations

### Sharded caches (high-throughput)

If profiling reveals lock contention under heavy concurrent load, the standard mitigation is **sharding**: split the cache into N independent segments, each with its own lock and linked list. Route keys to shards via a hash function. This reduces contention by a factor of N at the cost of slightly less precise global LRU ordering (each shard has its own LRU order).

```
shard_index = hash(key) % num_shards
```

This is the approach used by production caches like Go's `groupcache` and `bigcache`.

### Python's GIL caveat

In CPython, the GIL means only one thread executes Python bytecode at a time. A `threading.Lock` still matters for atomicity (a single `OrderedDict` operation like `move_to_end` may involve multiple bytecode instructions), but true parallelism requires `multiprocessing` or an async model. For async Python (e.g., `asyncio`), replace `threading.Lock` with `asyncio.Lock`.

---

## Testing Strategy

Both implementations should have tests covering:

| Category | Cases |
|---|---|
| **Basic operations** | Get miss, Get hit, Put new, Put update |
| **Eviction** | Insert beyond capacity evicts LRU entry, recently accessed entries survive |
| **Edge cases** | Capacity of 1, Get then Put same key, Delete nonexistent key |
| **Concurrency** | Parallel Gets/Puts from multiple threads/goroutines with race detector (`go test -race`) |
| **Ordering** | Verify that Get promotes an entry (doesn't get evicted next) |

In Go, the `-race` flag is essential — it catches data races that `sync.Mutex` should prevent. In Python, `concurrent.futures.ThreadPoolExecutor` with shared cache instances is a good stress-test pattern.

---

## Summary: Recommended Approach

| Aspect | Python | Go |
|---|---|---|
| **Data structure** | `OrderedDict` | `container/list` + `map` (or hand-rolled list if perf-critical) |
| **Concurrency** | `threading.Lock` | `sync.Mutex` |
| **Type safety** | `Generic[K, V]` type hints | `[K comparable, V any]` generics |
| **Lines of code** | ~40 | ~80 |
| **Key advantage** | Leverages C-optimized stdlib | Full control, no GIL, true parallelism |

The Python version is intentionally concise — `OrderedDict` does the heavy lifting. The Go version is more verbose because it builds the linked-list mechanics explicitly, but remains straightforward and idiomatic.

Both versions prioritize:
- **Maintainability**: No clever tricks; straightforward map + list pattern that any backend engineer can read and modify.
- **Readability**: Clear method names, type annotations/generics, no premature optimization.
- **Conciseness**: Minimal code surface; complexity is added only when a specific requirement demands it.
