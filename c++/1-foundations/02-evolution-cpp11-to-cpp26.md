# Chapter 2: Evolution from C++11 to C++26

Understanding **what each standard added** helps you read real-world codebases and choose the right feature for each problem.

## C++11 — The Big Bang

C++11 was the largest change since C++98. Treat it as the baseline for "modern C++."

### Language Features

| Feature | Purpose |
|---------|---------|
| Move semantics | Transfer resources without copying |
| Rvalue references `T&&` | Bind to temporaries |
| `auto` / `decltype` | Type deduction |
| Range-for | Iterate containers cleanly |
| Lambdas | Inline function objects |
| `nullptr` | Type-safe null pointer |
| `constexpr` | Compile-time computation |
| Strong enums `enum class` | Scoped enumerations |
| `override` / `final` | Explicit virtual control |
| Variadic templates | Parameter packs |
| `thread`, `mutex`, `atomic` | Standard threading |

### Library Additions

```cpp
#include <memory>    // unique_ptr, shared_ptr
#include <thread>    // std::thread
#include <chrono>    // time durations
#include <tuple>     // heterogeneous tuples
#include <unordered_map>
```

**Example — move semantics birth:**

```cpp
std::vector<std::string> make_names() {
    std::vector<std::string> v{"Alice", "Bob"};
    return v;  // C++11: move, not copy (NRVO may elide entirely)
}
```

## C++14 — Quality of Life

| Feature | Example |
|---------|---------|
| Generic lambdas | `[](auto a, auto b) { return a + b; }` |
| `std::make_unique` | `auto p = std::make_unique<int>(42);` |
| Binary literals | `0b1010` |
| `[[deprecated]]` | Mark APIs obsolete |

## C++17 — Practical Abstractions

### Language

```cpp
// Structured bindings
std::map<std::string, int> m{{"a", 1}};
for (const auto& [key, value] : m) { /* ... */ }

// if with initializer
if (auto it = m.find("x"); it != m.end()) { /* use it */ }

// Class template argument deduction (CTAD)
std::pair p{1, 2.0};  // pair<int, double>
```

### Library Highlights

```cpp
#include <optional>
#include <variant>
#include <any>
#include <string_view>
#include <filesystem>

std::optional<int> parse(std::string_view s);
std::variant<int, std::string> v = 42;
std::filesystem::path p = "/tmp/data.txt";
```

**`std::string_view`** — non-owning view into string data; avoids copies in APIs.

## C++20 — Major Paradigm Extensions

### Concepts

Constrain templates with readable requirements:

```cpp
template<std::integral T>
T gcd(T a, T b) {
    while (b != 0) { auto t = b; b = a % b; a = t; }
    return a;
}
```

### Coroutines

```cpp
#include <coroutine>

// Suspend/resume functions — async without callback hell
// (see Concurrency part for full treatment)
```

### Modules

```cpp
export module math;
export int add(int, int);
```

### Ranges

```cpp
#include <ranges>
auto evens = v | std::views::filter([](int n){ return n % 2 == 0; })
              | std::views::transform([](int n){ return n * 2; });
```

### Other C++20

- **Spaceship operator** `<=>` for three-way comparison
- **`consteval`** — must evaluate at compile time
- **`format`** — type-safe formatting (precursor to C++23 `print`)
- **Jthread** — joining thread with stop token

## C++23 — Refinement and Safety

| Feature | Notes |
|---------|-------|
| `std::print` / `println` | `{fmt}`-style output |
| `std::expected<T,E>` | Rust-like Result |
| `std::generator` | Coroutine-based lazy sequences |
| Deducing `this` | Simplifies CRTP and mixins |
| `std::move_only_function` | `std::function` without copy |
| `if consteval` | Branch compile-time vs runtime |
| Multidimensional `mdspan` | Non-owning N-D array view |

```cpp
#include <print>
std::println("Hello, {}!", "world");

#include <expected>
std::expected<int, std::string> div(int a, int b) {
    if (b == 0) return std::unexpected("zero");
    return a / b;
}
```

## C++26 — Reflection, Safety, Contracts, Execution

C++26 completed technical work in March 2026. Highlights:

### 1. Static Reflection

Programs can inspect types **at compile time** and generate code:

```cpp
// Conceptual C++26 — exact syntax per final standard
// Iterate members of a struct, generate serializers, enum-to-string, etc.
```

Enables serialization, ORM-like mappings, and metaprogramming without external code generators.

### 2. Memory Safety Improvements

- Reading **uninitialized locals** becomes defined behavior (diagnosed/error)
- **Hardened standard library** — optional bounds checking on `vector`, `span`, `string` subscripts (implementation flag)

Recompiling existing code can improve safety with minimal source changes.

### 3. Contracts

```cpp
// Conceptual — pre/postconditions on functions
int divide(int a, int b)
    [[pre: b != 0]]
    [[post: return: r != 0 || a == 0]]
{
    return a / b;
}
```

Replaces ad-hoc `assert` for API contracts; visible to callers and static analysis.

### 4. `std::execution`

Unified **sender/receiver** model for async and parallel work:

```cpp
#include <execution>
// Compose schedulers, senders, receivers
// Integrates with coroutines; structured concurrency
```

See the Concurrency chapter for comparison with `std::thread` and coroutines.

## Feature Availability Timeline

```mermaid
timeline
    title C++ Standards
    2011 : C++11 move auto threads
    2014 : C++14 make_unique
    2017 : C++17 optional filesystem
    2020 : C++20 concepts coroutines ranges
    2023 : C++23 print expected
    2026 : C++26 reflection contracts execution
```

**Practical advice:** Target **C++17** for broad compatibility; **C++20** for new greenfield projects; adopt **C++23/26** features as your toolchain matures.

## Checking Compiler Support

```cpp
#if __cplusplus >= 202002L
// C++20 available
#endif

// Or compiler-specific:
// __has_include(<print>)
// __cpp_concepts
```

[cppreference compiler support tables](https://en.cppreference.com/w/cpp/compiler_support) list feature-by-feature status.

## Migrating Legacy Code

1. Enable warnings: `-Wall -Wextra -Wconversion`
2. Replace `NULL` → `nullptr`, typedef → `using`
3. Replace owning raw pointers → smart pointers
4. Add `override` to virtual overrides
5. Use `enum class` instead of plain `enum`
6. Introduce `constexpr` where possible
7. Gradually adopt ranges and concepts in new code only

## Spark Engine in Practice

Spark's `CMakeLists.txt` targets **C++23** and uses features from nearly every standard generation covered in this chapter:

| Standard | Feature in Spark |
|----------|------------------|
| C++11 | `enum class`, move semantics, `std::thread`, lambdas, `nullptr` |
| C++14 | `std::make_unique` equivalent (`MakeUnique`) |
| C++17 | `if constexpr` in `GameObjectHasAllComponents`, `[[nodiscard]]` |
| C++20 | `concept DerivedFrom`, `requires` clauses on `AdoptUiChild` |
| C++23 | `std::format`-style patterns via custom `Utf8String`; chrono in `Engine.cpp` |

Spark does **not** yet use C++26 features (`std::execution`, reflection) — the engine sticks to C++23 as the highest common denominator across MSVC, Clang, and GCC.

Notable **deliberate omissions** that mirror migration advice:

- Raw owning pointers are rare — `UniquePtr` / `SharedPtr` wrap almost all heap allocation
- Plain `enum` is gone — every discriminated type is `enum class`
- `override` is on every virtual hook in `GameComponent` subclasses

When reading Spark source, note which features are engine-local reimplementations (`UniquePtr`, `Array`) versus standard library usage (`std::chrono`, `std::filesystem`, `std::thread`, `std::sort`).

## Chapter Summary

- **C++11** is the foundation: move, smart pointers, lambdas, concurrency
- **C++17/20** add utilities, concepts, coroutines, ranges
- **C++23** adds `print`, `expected`, multidimensional spans
- **C++26** adds reflection, contracts, hardened STL, `std::execution`

**Next:** [Building and Best Practices](03-building-and-best-practices.md)
