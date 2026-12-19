# Chapter: Concepts and Constraints (C++20)

**Concepts** name requirements on template parameters — clearer errors and self-documenting generic code.

## Defining Concepts

```cpp
#include <concepts>

template<typename T>
concept Integral = std::is_integral_v<T>;

template<Integral T>
T gcd(T a, T b) {
    while (b != 0) { T t = b; b = a % b; a = t; }
    return a;
}
```

## `requires` Expressions

```cpp
template<typename T>
concept Addable = requires(T a, T b) {
    { a + b } -> std::convertible_to<T>;
};

template<typename T>
concept Container = requires(T c) {
    typename T::value_type;
    { c.begin() } -> std::input_iterator;
    { c.end() } -> std::input_iterator;
    { c.size() } -> std::convertible_to<std::size_t>;
};
```

## Standard Concepts

```cpp
#include <concepts>

template<std::copyable T>
void store(T value);

template<std::ranges::range R>
void print_all(R&& r);

void sort(std::ranges::random_access_range auto& r) {
    std::ranges::sort(r);
}
```

## Abbreviated Function Templates

```cpp
void f(std::integral auto x) { /* ... */ }

template<std::ranges::range R>
void g(R&& r) { /* ... */ }
```

## Constraining Class Templates

```cpp
template<typename T>
    requires std::default_initializable<T> && std::copyable<T>
class RingBuffer { /* ... */ };
```

## `requires` Clause Ordering

```cpp
template<typename T>
    requires Addable<T>
T add_twice(T x) { return x + x; }
```

## Better Error Messages

Without concepts:

```
error: no match for 'operator<' in 'a < b'
  ... 50 lines of instantiate ...
```

With concepts:

```
error: constraint 'Sortable<T>' not satisfied
```

## Concepts vs SFINAE

| SFINAE (`enable_if`) | Concepts |
|----------------------|----------|
| Verbose | Readable |
| Hard errors deep in template | Early constraint failure |
| C++11 era | C++20 preferred |

## Afire Engine in Practice

Afire ships without relying on `<concepts>` for every constraint — it implements a custom `DerivedFrom` concept using classic type-trait techniques, then uses C++20 `requires` at call sites:

```cpp
// afire/include/afire/core/TypeTraits.hpp
template<typename Derived, typename Base>
inline constexpr bool IsDerivedFromV =
    Detail::IsPublicSubobjectPointerUpcastV<RemoveCvT<Derived>, RemoveCvT<Base>>;

template<typename Derived, typename Base>
concept DerivedFrom = IsDerivedFromV<Derived, Base>;
```

The implementation probes whether `static_cast<const volatile Base*>(static_cast<const volatile Derived*>(nullptr))` is well-formed — private or protected inheritance fails at compile time, just like `std::derived_from`.

`AdoptUiChild` constrains the template parameter so only real UI elements can be adopted into a parent:

```cpp
// afire/include/afire/ui/afire/UiChild.hpp
template<typename T>
    requires DerivedFrom<T, IUiElement>
inline void AdoptUiChild(IUiElement& parent, UniquePtr<T> child) {
    if (child) {
        parent.AddChild(UniquePtr<IUiElement>(
            static_cast<IUiElement*>(child.Release())));
    }
}
```

Without the concept, a typo like `AdoptUiChild(parent, MoveTemp(mesh))` would fail deep inside `AddChild` with a confusing error. With `requires DerivedFrom<T, IUiElement>`, the compiler rejects it at the call site.

`GameObject::AddComponent<T>` uses `static_assert(std::is_base_of_v<GameComponent, T>)` — the pre-concepts equivalent of the same idea.

## Chapter Summary

- **Concepts** document and enforce template requirements
- **`requires`** checks syntax and return types
- Use **standard concepts** from `<concepts>` and `<ranges>`
- Prefer concepts over SFINAE for new code

**Next:** [Template Metaprogramming](05-template-metaprogramming.md)
