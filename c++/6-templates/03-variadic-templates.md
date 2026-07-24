---
title: Variadic Templates
order: 3
---

# Chapter: Variadic Templates

**Variadic templates** accept any number of template arguments — power behind `std::tuple`, `std::print`, and `emplace`.

## Parameter Packs

```cpp
template<typename... Args>
void log(Args&&... args) {
    (std::println("{}", std::forward<Args>(args)), ...);  // C++17 fold
}

log(1, "hi", 3.14);
```

`Args...` is a **template parameter pack**; `args...` is a **function parameter pack**.

## Expanding Packs

```cpp
template<typename... Ts>
auto sum(Ts... values) {
    return (values + ...);  // unary right fold
}

sum(1, 2, 3, 4);  // 10
```

| Fold | Syntax |
|------|--------|
| Unary right | `(args op ...)` |
| Unary left | `(... op args)` |
| Binary right | `(init op ... op args)` |

## Recursive Pattern (Pre-C++17)

```cpp
template<typename T>
T sum(T v) { return v; }

template<typename T, typename... Rest>
T sum(T first, Rest... rest) {
    return first + sum(rest...);
}
```

## Variadic Class — `tuple` Sketch

```cpp
template<typename... Ts>
struct Tuple;

template<>
struct Tuple<> {};

template<typename Head, typename... Tail>
struct Tuple<Head, Tail...> {
    Head head;
    Tuple<Tail...> tail;
};
```

Use `std::tuple` in production.

## `sizeof...`

```cpp
template<typename... Args>
constexpr std::size_t count = sizeof...(Args);
static_assert(count<int, double, char> == 3);
```

## Perfect Forwarding with Variadics

```cpp
template<typename T, typename... Args>
std::unique_ptr<T> make_unique(Args&&... args) {
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));
}
```

## `std::apply` (C++17)

```cpp
auto t = std::make_tuple(1, 2.0, "x");
std::apply([](int a, double b, const char* c) {
    std::println("{} {} {}", a, b, c);
}, t);
```

## Chapter Summary

- **`typename... Args`** — variadic template parameters
- **Fold expressions** (C++17) replace most recursion
- Foundation of **`tuple`**, **`emplace`**, **`format`**
- Combine with **`std::forward`** for perfect forwarding

**Next:** [Concepts and Constraints (C++20)](04-concepts-and-constraints.html)
