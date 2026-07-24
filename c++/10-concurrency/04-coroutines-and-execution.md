---
title: Coroutines and std::execution
order: 4
---

# Chapter: Coroutines and std::execution

C++20 **coroutines** suspend/resume functions. C++26 **`std::execution`** unifies async with sender/receiver.

## Coroutines — Keywords

A function is a coroutine if it uses `co_await`, `co_yield`, or `co_return`:

```cpp
#include <coroutine>
#include <optional>

template<typename T>
struct Generator {
    struct promise_type {
        T current;
        auto get_return_object() {
            return Generator{std::coroutine_handle<promise_type>::from_promise(*this)};
        }
        auto initial_suspend() { return std::suspend_always{}; }
        auto final_suspend() noexcept { return std::suspend_always{}; }
        void unhandled_exception() { throw; }
        auto yield_value(T value) {
            current = value;
            return std::suspend_always{};
        }
        void return_void() {}
    };

    std::coroutine_handle<promise_type> h;
    explicit Generator(std::coroutine_handle<promise_type> handle) : h{handle} {}
    ~Generator() { if (h) h.destroy(); }

    std::optional<T> next() {
        if (h.done()) return std::nullopt;
        h.resume();
        if (h.done()) return std::nullopt;
        return h.promise().current;
    }
};

Generator<int> iota(int n) {
    for (int i = 0; i < n; ++i)
        co_yield i;
}
```

## `co_await`

Suspends until **awaitable** completes — async I/O wrappers integrate here.

## `std::generator` (C++23)

Standard lazy generator — use instead of hand-rolled promise types when available:

```cpp
#include <generator>

std::generator<int> range(int n) {
    for (int i = 0; i < n; ++i)
        co_yield i;
}
```

## Coroutines vs Threads

| Threads | Coroutines |
|---------|------------|
| OS preemption | Cooperative suspend |
| Stack per thread (~MB) | Heap-allocated frame |
| Good for CPU parallel | Good for async I/O |

## `std::execution` (C++26)

Sender/receiver model for structured concurrency:

```cpp
#include <execution>

// Conceptual — APIs per final standard
// scheduler -> sender -> connect -> receiver
// compose with then, when_all, transfer
```

Goals:

- **Data-race-free by construction** when using structured scopes
- Integrate with **coroutines** (`task` types)
- Unified **parallel algorithms** and I/O

### Compared to `std::async`

| `async` + `future` | `std::execution` |
|--------------------|------------------|
| Simple tasks | Composable pipelines |
| Fire-and-forget pitfalls | Explicit schedulers |
| Limited cancellation | Structured lifetime nesting |

## Parallel Algorithms (C++17)

```cpp
#include <execution>
std::sort(std::execution::par_unseq, v.begin(), v.end());
```

Requires thread-safe element access; distinct from `std::execution` C++26 framework.

## Chapter Summary

- **Coroutines** — `co_await`, `co_yield`, `co_return` for async generators
- **`std::generator`** (C++23) — standard lazy sequences
- **`std::execution`** (C++26) — sender/receiver async model
- Match tool to problem: threads for CPU, coroutines for I/O, execution for composition

**Next:** [Creational Patterns](../design-patterns/01-creational-patterns.html)
