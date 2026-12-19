# Chapter: Synchronization

**Mutexes** and **locks** protect shared data so only one thread mutates at a time (or readers/writers coordinate).

## `std::mutex`

```cpp
#include <mutex>

std::mutex m;
int counter = 0;

void increment() {
    std::lock_guard lock{m};
    ++counter;
}
```

**RAII:** `lock_guard` unlocks on scope exit — even with exceptions.

## `std::unique_lock`

Flexible locking — defer, try, timed:

```cpp
std::unique_lock lock{m, std::defer_lock};
if (lock.try_lock()) {
    // ...
}
lock.unlock();
// can relock
```

Required for **`std::condition_variable`**.

## `std::scoped_lock` (C++17)

Lock **multiple** mutexes deadlock-free:

```cpp
std::mutex m1, m2;
std::scoped_lock lock{m1, m2};
// both locked in consistent global order
```

## `std::shared_mutex` (C++17)

Many readers OR one writer:

```cpp
std::shared_mutex rw;
{
    std::shared_lock read{rw};
    read_map();
}
{
    std::unique_lock write{rw};
    update_map();
}
```

## Condition Variables

```cpp
std::mutex m;
std::condition_variable cv;
std::queue<Task> queue;
bool done = false;

void producer() {
    {
        std::lock_guard lock{m};
        queue.push(task);
    }
    cv.notify_one();
}

void consumer() {
    std::unique_lock lock{m};
    cv.wait(lock, [] { return !queue.empty() || done; });
    if (!queue.empty()) {
        auto t = queue.front();
        queue.pop();
        lock.unlock();
        process(t);
    }
}
```

Always wait in a **loop** with predicate — spurious wakeups.

## Deadlock Avoidance

1. Lock ordering — always acquire `m1` before `m2`
2. `scoped_lock` for multiple mutexes
3. Minimize lock scope
4. Prefer message passing / lock-free queues when possible

## `std::call_once`

```cpp
std::once_flag flag;
std::call_once(flag, [] { init_expensive(); });
```

Thread-safe one-time initialization.

## Thread-Local Storage

```cpp
thread_local int tls_id = 0;
```

Per-thread copy — no locking for thread-private state.

## Afire Engine in Practice

`GameWorldAssetLoader` is Afire's primary multi-threaded subsystem — a classic **producer/consumer** with mutex and condition variable:

```cpp
// afire/include/afire/scene/GameWorldAssetLoader.hpp
class GameWorldAssetLoader {
    mutable std::mutex mutex;
    std::condition_variable cv;
    std::thread worker;
    std::atomic<bool> stop{false};
    Array<PendingJob> pendingJobs;
};
```

**Main thread** (producer) calls `RequestGltf(path)` — enqueues a job and `notify_one()`.

**Worker thread** (consumer) runs `WorkerLoop()`:

```cpp
void GameWorldAssetLoader::WorkerLoop() {
    for (;;) {
        PendingJob job{};
        {
            std::unique_lock<std::mutex> lock(mutex);
            cv.wait(lock, [this]() {
                return stop.load() || !pendingJobs.IsEmpty();
            });
            if (stop.load() && pendingJobs.IsEmpty()) {
                return;
            }
            job = pendingJobs[0];
            pendingJobs.RemoveAt(0);
        }
        // decode GLTF / texture outside the lock — long I/O
        // push result to completed queue under lock
    }
}
```

Key patterns from this chapter in one class:

- **`unique_lock` + `condition_variable`** — worker sleeps until work arrives
- **Predicate to `wait`** — guards against spurious wakeups
- **`lock_guard`** — short critical sections when updating `states` hash map
- **`atomic<bool> stop`** — lock-free shutdown flag visible to both threads
- **Small critical sections** — heavy file I/O and mesh decoding happen **outside** the mutex

`Pump(GameWorld&)` on the main thread commits completed assets into caches — only the main thread touches `GameWorld`, avoiding data races on ECS state.

Afire does **not** use `std::async` or futures for asset loading — explicit threads give predictable latency for a game frame budget. Contrast this with the `std::future` patterns in the previous chapter.

## Chapter Summary

- **`lock_guard`** / **`scoped_lock`** for simple mutual exclusion
- **`shared_mutex`** for read-heavy workloads
- **`condition_variable`** — wait for events with predicate
- Keep critical sections **small**; avoid holding locks while doing I/O

**Next:** [Atomics and Memory Model](03-atomics-memory-model.md)
