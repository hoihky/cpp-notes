---
title: unique_ptr, shared_ptr, weak_ptr
order: 1
---

# Chapter: unique_ptr, shared_ptr, weak_ptr

Smart pointers encode **ownership** in the type system, pairing with RAII to eliminate most `delete` calls.

## `std::unique_ptr` — Exclusive Ownership

```cpp
#include <memory>

auto p = std::make_unique<int>(42);
// std::unique_ptr<int> p{new int{42}};  // avoid naked new

*p = 100;
auto q = std::move(p);  // transfer ownership
// p is nullptr now
```

| Property | Behavior |
|----------|----------|
| Copy | **Deleted** |
| Move | **Transfer** ownership |
| Size | Same as raw pointer (usually) |
| Deleter | Customizable (function, lambda, stateful) |

### Custom Deleter

```cpp
auto file = std::unique_ptr<FILE, decltype(&fclose)>{
    fopen("data.txt", "r"),
    &fclose
};
```

### `unique_ptr` with Arrays

```cpp
auto arr = std::make_unique<int[]>(100);
arr[0] = 1;  // C++11 — no make_unique for array until C++14 partial / use vector
```

Prefer `std::vector` over `unique_ptr<T[]>` unless interfacing with C APIs.

## `std::shared_ptr` — Shared Ownership

```cpp
auto a = std::make_shared<Widget>("gui");
std::shared_ptr<Widget> b = a;  // refcount = 2

b.reset();  // refcount = 1
// Widget destroyed when a goes out of scope
```

**Control block** stores refcount + weak count + deleter. `make_shared` allocates object + control block **once** (cache-friendly).

### Aliasing Constructor

```cpp
std::shared_ptr<Data> data = std::make_shared<Data>();
std::shared_ptr<int> view(data, &data->value);  // shares lifetime with data
```

## `std::weak_ptr` — Non-Owning Observer

Breaks **shared_ptr cycles**:

```cpp
struct Node {
    std::shared_ptr<Node> next;
    std::weak_ptr<Node> prev;  // weak — doesn't keep parent alive
};

std::weak_ptr<Widget> w = a;
if (auto locked = w.lock()) {
    locked->use();  // shared_ptr — temporary ownership
}
```

`expired()` checks if object gone without locking.

## `make_unique` / `make_shared`

```cpp
auto u = std::make_unique<Widget>(1, "x");
auto s = std::make_shared<Widget>(1, "x");
```

**Always prefer** over `new` — exception-safe, concise.

## Ownership Guidelines

| Situation | Choice |
|-----------|--------|
| Single owner | `unique_ptr` |
| Shared lifetime | `shared_ptr` |
| Cache / observer / cycle break | `weak_ptr` |
| Non-owning borrow | raw pointer or `T&` / `std::span` |
| Stack object | value type — no pointer |

**Core Guideline:** don't use `shared_ptr` by default — ownership should be clear; share only when needed.

## `shared_ptr` Thread Safety

- **Reference count** updates are atomic
- **Object** itself is NOT thread-safe — synchronize access to `*ptr`

## Converting unique → shared

```cpp
auto u = std::make_unique<Widget>();
std::shared_ptr<Widget> s = std::move(u);
// u is null
```

Reverse is impossible without cloning.

## `enable_shared_from_this`

```cpp
class Connection : public std::enable_shared_from_this<Connection> {
public:
    std::shared_ptr<Connection> get_ptr() {
        return shared_from_this();  // must already be managed by shared_ptr
    }
};

auto c = std::make_shared<Connection>();
auto self = c->get_ptr();
```

## Chapter Summary

- **`unique_ptr`** — default owning pointer; move-only
- **`shared_ptr`** — shared lifetime; `make_shared` preferred
- **`weak_ptr`** — break cycles; `lock()` to use temporarily
- **`make_unique` / `make_shared`** — no naked `new`

**Next:** [RAII and Resource Management](02-raii-and-resource-management.html)
