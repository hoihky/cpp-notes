---
title: Threads, Futures, and async
order: 1
---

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

## Chapter Summary

- **`std::thread`** — low-level OS thread; must join
- **`jthread`** — preferred; auto-join + stop token
- **`async` / `future`** — async results without manual thread management
- Avoid **data races** — use mutexes or atomics (next chapter)

**Next:** [Synchronization](02-synchronization.html)
