---
title: Template Metaprogramming
order: 5
---

# Chapter: Template Metaprogramming

**Template metaprogramming (TMP)** runs computation at **compile time** — zero runtime cost for results known from types and constants.

## `constexpr` Functions (Prefer Over TMP)

```cpp
constexpr int factorial(int n) {
    return (n <= 1) ? 1 : n * factorial(n - 1);
}

static_assert(factorial(5) == 120);

constexpr int arr[factorial(4)];  // size 24 at compile time
```

Modern code uses **`constexpr`** first; classic TMP when types drive logic.

## `std::integral_constant` and Type Traits

```cpp
#include <type_traits>

static_assert(std::is_same_v<std::remove_reference_t<int&>, int>);
static_assert(std::is_move_constructible_v<std::vector<int>>);

if constexpr (std::is_trivially_copyable_v<T>) {
    std::memcpy(dst, src, n);
} else {
    // element-wise copy
}
```

## Compile-Time Branching

```cpp
template<typename T>
void serialize(T value) {
    if constexpr (std::is_arithmetic_v<T>)
        write_bytes(&value, sizeof(T));
    else
        serialize_object(value);
}
```

## Classic TMP: Recursive Templates

```cpp
template<unsigned N>
struct Fib {
    static constexpr unsigned value = Fib<N - 1>::value + Fib<N - 2>::value;
};

template<>
struct Fib<0> { static constexpr unsigned value = 0; };

template<>
struct Fib<1> { static constexpr unsigned value = 1; };

static_assert(Fib<10>::value == 55);
```

## `std::tuple` Algorithms

```cpp
template<typename Tuple, std::size_t... Is>
void print_tuple_impl(const Tuple& t, std::index_sequence<Is...>) {
    (std::println("{}", std::get<Is>(t)), ...);
}

template<typename... Ts>
void print_tuple(const std::tuple<Ts...>& t) {
    print_tuple_impl(t, std::index_sequence_for<Ts...>{});
}
```

## C++26 Reflection (Preview)

Static reflection will reduce boilerplate TMP for serialization and enum mapping — generate code from `struct` members at compile time.

## TMP Guidelines

1. Prefer **`constexpr`** functions over template recursion
2. Use **`<type_traits>`** before writing traits
3. Keep TMP readable — comment complex metafunctions
4. Limit depth — compile times explode on deep recursion

## Chapter Summary

- **TMP** computes at compile time via templates and `constexpr`
- **Type traits** query and transform types
- **`if constexpr`** simplifies compile-time branches
- Use **`constexpr`** algorithms when values suffice; TMP for type-level logic

**Next:** [Threads, Futures, and async](../concurrency/01-threads-futures-async.html)
