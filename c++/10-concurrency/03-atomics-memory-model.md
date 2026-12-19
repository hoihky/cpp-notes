# Chapter: Atomics and Memory Model

**Atomics** provide lock-free operations on single variables with defined **memory ordering** semantics.

## `std::atomic`

```cpp
#include <atomic>

std::atomic<int> counter{0};

void increment() {
    counter.fetch_add(1, std::memory_order_relaxed);
}

int load() {
    return counter.load(std::memory_order_acquire);
}
```

No mutex — hardware atomic instructions (when lock-free).

## Lock-Free Check

```cpp
std::atomic<int> a;
assert(a.is_lock_free());
```

## Memory Orders

| Order | Guarantees |
|-------|------------|
| `relaxed` | Atomicity only — no ordering |
| `acquire` | Reads after this cannot move before |
| `release` | Writes before this cannot move after |
| `acq_rel` | Both on read-modify-write |
| `seq_cst` | Sequential consistency — default, strongest |

```cpp
std::atomic<bool> ready{false};
std::atomic<int> data{0};

// Thread 1
data.store(42, std::memory_order_relaxed);
ready.store(true, std::memory_order_release);

// Thread 2
while (!ready.load(std::memory_order_acquire)) { /* spin */ }
assert(data.load(std::memory_order_relaxed) == 42);
```

## Compare-Exchange

```cpp
int expected = 5;
int desired = 10;
if (counter.compare_exchange_strong(expected, desired)) {
    // swapped if counter was 5; expected updated to actual on failure
}
```

Foundation of lock-free data structures.

## `std::atomic_flag` — Spinlock

```cpp
std::atomic_flag lock = ATOMIC_FLAG_INIT;

while (lock.test_and_set(std::memory_order_acquire)) { /* spin */ }
// critical section
lock.clear(std::memory_order_release);
```

## Data Races

**Data race** — concurrent access, at least one write, no synchronization → **undefined behavior**.

Atomics, mutexes, and immutable data prevent races.

## False Sharing

Two atomics on same cache line — threads ping-pong cache. Pad with `alignas(64)`:

```cpp
struct alignas(64) PaddedCounter {
    std::atomic<int> count{0};
};
```

## Afire Engine in Practice

`GameWorldAssetLoader` uses atomics for **lock-free flags** while mutex protects shared data structures:

```cpp
std::atomic<bool> stop{false};
std::atomic<bool> started{false};

void Start() {
    if (started.exchange(true)) { return; }  // only once
    stop.store(false);
    worker = std::thread([this]() { WorkerLoop(); });
}

void Shutdown() {
    if (!started.exchange(false)) { return; }
    stop.store(true);
    cv.notify_all();
    worker.join();
}
```

**`exchange`** — atomically sets `started` to `true` and returns the previous value; if already `true`, `Start()` is a no-op. Same idiom for idempotent `Shutdown()`.

**`load` / `store`** — `WorkerLoop` checks `stop.load()` in the wait predicate without holding the mutex for the flag read — the atomic is the cross-thread signal; the mutex protects `pendingJobs`.

Afire does **not** use `memory_order_relaxed` explicitly — defaults to `seq_cst`, which is correct when unsure (as this chapter recommends).

No lock-free queues or `compare_exchange` loops in Afire — atomics coordinate thread lifecycle; mutex + condition variable handle the job queue.

## Chapter Summary

- **`std::atomic`** for lock-free counters, flags, pointers
- Choose **memory order** — `relaxed` when safe; `seq_cst` when unsure
- **`compare_exchange`** for lock-free algorithms
- Prevent **data races** — UB in C++

**Next:** [Coroutines and std::execution](04-coroutines-and-execution.md)
