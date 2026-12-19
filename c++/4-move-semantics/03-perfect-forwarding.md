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

## Afire Engine in Practice

Afire names its forwarding utilities `MoveTemp` and `Forward` (same semantics as `std::move` and `std::forward`):

```cpp
// afire/include/afire/core/Utility.hpp
template<typename T>
constexpr typename RemoveReference<T>::Type&& MoveTemp(T&& value) noexcept {
    return static_cast<typename RemoveReference<T>::Type&&>(value);
}

template<typename T>
constexpr T&& Forward(typename RemoveReference<T>::Type& value) noexcept {
    return static_cast<T&&>(value);
}
```

`MakeUnique` is the canonical perfect-forwarding factory — arguments keep their value category all the way to `new T(...)`:

```cpp
template<typename T, typename... Args>
UniquePtr<T> MakeUnique(Args&&... args) {
    return UniquePtr<T>(new T(Forward<Args>(args)...));
}
```

`GameObject::AddComponent<T, Args...>` is a member-template factory with the same pattern:

```cpp
template<typename T, typename... Args>
T* AddComponent(Args&&... args) {
    static_assert(std::is_base_of_v<GameComponent, T>);
    auto ptr = MakeUnique<T>(Forward<Args>(args)...);
    // ...
}
```

If you pass an lvalue `config` object, `T` is constructed with a copy; if you pass `MoveTemp(config)`, it is move-constructed — all without overload explosion.

`Scene::ForEachDrawableInViewFrustum` forwards a callable without knowing whether the caller passed a lambda, a function object, or a moved `std::function`:

```cpp
template<typename Fn>
void ForEachDrawableInViewFrustum(Fn&& fn) {
    // ...
    std::forward<Fn>(fn)(drawable);
}
```

This is the same technique behind `std::vector::emplace`, `std::thread` constructors, and every modern C++ factory.

## Chapter Summary

- **Forwarding reference** = `T&&` with deduced `T`
- **`std::forward<T>`** preserves lvalue/rvalue through wrappers
- Used in **`make_unique`**, **`emplace`**, perfect factory functions
- Don't confuse forwarding refs with concrete `void f(int&&)`

**Next:** [unique_ptr, shared_ptr, weak_ptr](../5-smart-pointers/01-unique-shared-weak.md)
