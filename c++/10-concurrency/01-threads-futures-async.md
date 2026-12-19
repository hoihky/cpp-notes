# Chapter: Threads, Futures, and async

C++11 added a **standard threading library** — threads, futures, and async tasks for concurrent execution.

## `std::thread`

```cpp
#include <thread>
#include <iostream>

void worker(int id) {
    std::println("thread {}", id);
}

int main() {
    std::thread t1{worker, 1};
    std::thread t2{[] { std::println("lambda thread"); }};

    t1.join();   // wait for completion
    t2.join();
}
```

**Always** `join()` or `detach()` before `thread` destructor — otherwise `std::terminate`.

## Passing Arguments

```cpp
void process(std::string s, int n);

std::string data = "payload";
std::thread t{process, std::move(data), 42};
// data moved — empty in main thread
```

By default copies decay to `thread` internals; use `std::ref` for references:

```cpp
void inc(int& x) { ++x; }
int v = 0;
std::thread t{inc, std::ref(v)};
```

## `std::jthread` (C++20)

Auto-joins on destruction; supports **stop tokens**:

```cpp
std::jthread jt{[](std::stop_token st) {
    while (!st.stop_requested()) {
        do_work();
    }
}};
jt.request_stop();
```

## `std::async` and `std::future`

```cpp
#include <future>

int compute();

std::future<int> fut = std::async(std::launch::async, compute);
// ... do other work ...
int result = fut.get();  // blocks until ready
```

| Policy | Behavior |
|--------|----------|
| `async` | New thread if possible |
| `deferred` | Runs on `get()` in calling thread |
| `task` | Implementation-defined thread pool |

## `std::promise` / `std::future` Pair

```cpp
std::promise<int> prom;
std::future<int> fut = prom.get_future();

std::thread{[&prom] {
    prom.set_value(42);
}}.detach();

std::println("{}", fut.get());
```

## `std::packaged_task`

```cpp
std::packaged_task<int(int, int)> task{[](int a, int b) { return a + b; }};
auto fut = task.get_future();
std::thread{std::move(task), 3, 4}.join();
assert(fut.get() == 7);
```

## Thread Safety Basics

- Concurrent **reads** of const data — OK if no writers
- Concurrent **read + write** or **write + write** — data race unless synchronized
- **`mutable`** members in `const` methods still need sync if shared

## Hardware Concurrency

```cpp
unsigned n = std::thread::hardware_concurrency();
std::vector<std::jthread> pool;
for (unsigned i = 0; i < n; ++i)
    pool.emplace_back(worker, i);
```

## Afire Engine in Practice

Afire uses **`std::thread` directly** rather than `std::async` or futures — a deliberate choice for predictable latency in a game engine.

**Asset loader worker** — `GameWorldAssetLoader::Start()` spawns a background thread:

```cpp
void GameWorldAssetLoader::Start() {
    if (started.exchange(true)) { return; }
    stop.store(false);
    worker = std::thread([this]() { WorkerLoop(); });
}

void GameWorldAssetLoader::Shutdown() {
    // signal stop, notify cv, join worker
    if (worker.joinable()) {
        worker.join();
    }
}
```

The main thread enqueues jobs; the worker decodes GLTF, textures, and meshes; `Pump()` on the main thread commits results — classic **thread + handoff** without `std::future`.

**Video encode worker** — `VulkanVideoCapture` runs a similar `encodeThread` for off-thread video encoding.

**No `std::async`** — Afire avoids fire-and-forget futures because exception propagation and thread lifetime are harder to reason about than an explicit `join()` in `Shutdown()`.

**Contrast with coroutines** — asset loading could be modeled with `co_await` on I/O, but Afire uses blocking file reads on a worker thread + condition variable — simpler tooling, works on all C++23 compilers without coroutine runtime support.

When reading Afire concurrency code, note the pattern: **one long-lived worker thread per subsystem**, not a thread pool or async task graph.

## Chapter Summary

- **`std::thread`** — low-level OS thread; must join
- **`jthread`** — preferred; auto-join + stop token
- **`async` / `future`** — async results without manual thread management
- Avoid **data races** — use mutexes or atomics (next chapter)

**Next:** [Synchronization](02-synchronization.md)
