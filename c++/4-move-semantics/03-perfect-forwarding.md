---
title: Perfect Forwarding
order: 3
---

# Chapter: Perfect Forwarding

**Perfect forwarding** preserves the value category of arguments when passing them through a wrapper — essential for factory functions and emplacement.

## The Problem

```cpp
template<typename T>
void wrapper(T arg) {
    process(arg);  // always copy if T is int&
}

void process(int& x);   // needs lvalue
void process(int&& x);  // needs rvalue
```

Wrapper can't forward both without reference collapsing.

## Forwarding References

`T&&` in **deduced** template context is a **forwarding reference** (not rvalue reference):

```cpp
template<typename T>
void wrapper(T&& arg) {
    process(std::forward<T>(arg));
}
```

| Call | T deduced | `T&&` becomes |
|------|-----------|---------------|
| `wrapper(x)` | `int&` | `int&` |
| `wrapper(5)` | `int` | `int&&` |

**Reference collapsing:**

- `T& &` → `T&`
- `T& &&` → `T&`
- `T&& &&` → `T&&`

## `std::forward`

```cpp
#include <utility>

template<typename T>
void wrapper(T&& arg) {
    process(std::forward<T>(arg));
}
```

`std::forward<T>` — move if `T` is non-reference rvalue type; else pass as lvalue.

## `std::move` vs `std::forward`

| | `std::move` | `std::forward` |
|---|-------------|----------------|
| Use | Unconditional rvalue cast | Conditional — needs template `T` |
| When | You intend to move | Forwarding wrapper |

## Factory Example

```cpp
template<typename T, typename... Args>
std::unique_ptr<T> make_unique(Args&&... args) {
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));
}
```

`emplace_back` on `vector` uses same pattern:

```cpp
v.emplace_back(arg1, arg2);  // constructs in place, forwards args
```

## Pitfalls

### `T&&` is NOT always forwarding

```cpp
void f(int&& x);           // rvalue ref only — not template

template<typename T>
void g(T&& x);             // forwarding reference

template<typename T>
struct S {
    void h(T&& x);         // NOT forwarding — T already known
};
```

### Don't forward twice

```cpp
template<typename T>
void bad(T&& x) {
    foo(std::forward<T>(x));
    bar(std::forward<T>(x));  // second may move-from x — UB if both consume
}
```

### Rvalue reference members

Rare; usually store by value or `std::decay_t<T>`.

## Variadic Forwarding

```cpp
template<typename... Args>
void log_and_call(Args&&... args) {
    std::println("calling...");
    target(std::forward<Args>(args)...);
}
```

C++17 fold expressions:

```cpp
(template{std::forward<Args>(args)}, ...);
```

## Chapter Summary

- **Forwarding reference** = `T&&` with deduced `T`
- **`std::forward<T>`** preserves lvalue/rvalue through wrappers
- Used in **`make_unique`**, **`emplace`**, perfect factory functions
- Don't confuse forwarding refs with concrete `void f(int&&)`

**Next:** [unique_ptr, shared_ptr, weak_ptr](../smart-pointers/01-unique-shared-weak.html)
