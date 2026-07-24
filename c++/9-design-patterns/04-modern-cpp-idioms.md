---
title: Modern C++ Idioms
order: 4
---

# Chapter: Modern C++ Idioms

Patterns expressed idiomatically with C++11–26 features — often replacing GoF boilerplate.

## RAII (Resource Acquisition Is Initialization)

Every resource wrapped in scoped object — see Smart Pointers chapter.

## Rule of Zero / Five

Compose from standard types; define special members only when managing raw resources.

## Copy-and-Swap

Unified strong assignment operator.

## NVI (Non-Virtual Interface)

Public non-virtual calls private virtual hooks.

## Pimpl

`unique_ptr<Impl>` hides implementation — stable ABI, faster builds.

## Type Erasure

```cpp
class Drawable {
    struct Concept {
        virtual void draw() const = 0;
        virtual ~Concept() = default;
    };
    template<typename T>
    struct Model : Concept {
        T obj_;
        void draw() const override { obj_.draw(); }
    };
    std::unique_ptr<Concept> self_;
public:
    template<typename T>
    Drawable(T x) : self_{std::make_unique<Model<T>>(std::move(x))} {}
    void draw() const { self_->draw(); }
};
```

`std::function`, `std::any` provide similar at library level.

## CRTP (Curiously Recurring Template Pattern)

```cpp
template<typename Derived>
class Counter {
public:
    void increment() {
        static_cast<Derived*>(this)->increment_impl();
    }
};

class MyCounter : public Counter<MyCounter> {
    int n_{0};
public:
    void increment_impl() { ++n_; }
};
```

Static polymorphism — no vtable. C++23 **deducing `this`** simplifies mixin patterns.

## Tag Dispatch

```cpp
struct input_tag {};
struct forward_tag {};

template<typename Iter>
void advance_impl(Iter& it, int n, input_tag) {
    while (n--) ++it;
}

template<typename Iter>
void advance_impl(Iter& it, int n, forward_tag) {
    it += n;
}
```

Used inside STL implementations.

## Expression Templates (Advanced)

Delay evaluation in linear algebra libraries — niche; know it exists.

## Policy-Based Design

```cpp
template<typename T, typename Allocator = std::allocator<T>>
class vector { /* ... */ };
```

Compile-time strategy selection via template parameters.

## `enum class` Strong Typing

```cpp
enum class Color : std::uint8_t { Red, Green, Blue };
void set_color(Color c);
```

Safer than plain `enum`.

## `[[nodiscard]]`

```cpp
[[nodiscard]] std::error_code connect();
// connect();  // warning — ignored return
```

## `std::optional` / `expected` Instead of Sentinel Returns

```cpp
std::optional<User> find_user(Id id);
std::expected<Data, Error> load();
```

## Chapter Summary

- Modern C++ favors **RAII**, **smart pointers**, **variants**, **concepts**
- **CRTP** for static polymorphism; **Pimpl** for ABI
- **Type erasure** when runtime polymorphism without inheritance
- Use attributes and strong enums for safer APIs

**Next:** [Arrays and Dynamic Arrays](../data-structures/01-arrays-and-dynamic-arrays.html)
