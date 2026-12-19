# Chapter 1: Introduction to Modern C++

C++ is a multi-paradigm language: procedural, object-oriented, generic, and functional. **Modern C++** (C++11 and later) transformed how we write it — safer, clearer, and often faster than legacy styles.

## A Brief History

| Standard | Year | Highlights |
|----------|------|------------|
| C++98/03 | 1998/2003 | Templates, STL, exceptions |
| **C++11** | 2011 | Move semantics, `auto`, smart pointers, threads, lambdas |
| C++14 | 2014 | Generic lambdas, `std::make_unique` |
| C++17 | 2017 | `std::optional`, structured bindings, filesystem |
| C++20 | 2020 | Concepts, coroutines, modules, ranges |
| C++23 | 2023 | `std::expected`, `std::print`, deducing `this` |
| **C++26** | 2026 | Reflection, contracts, hardened library, `std::execution` |

If you learned C++ before 2011, much of what you were taught (`malloc`/`free` patterns, raw owning pointers everywhere) is no longer idiomatic.

## Why C++ Still Matters

- **Performance** — Predictable memory layout, no GC pauses, SIMD, cache control
- **Portability** — Runs on embedded devices through data centers
- **Ecosystem** — Games, browsers, databases, ML frameworks, operating systems
- **Interoperability** — Calls C APIs directly; used as the "glue" language

## Compilation Model

```mermaid
flowchart LR
    Src[.cpp / .h files] --> PP[Preprocessor]
    PP --> Comp[Compiler front-end]
    Comp --> IR[Optimization / IR]
    IR --> ASM[Machine code .o]
    ASM --> Link[Linker]
    Lib[Libraries] --> Link
    Link --> Exe[Executable]
```

### Translation Units

Each `.cpp` file is compiled **independently** into an object file. The **linker** merges object files and resolves symbols.

```cpp
// math.hpp
#pragma once
int add(int a, int b);

// math.cpp
int add(int a, int b) { return a + b; }

// main.cpp
#include "math.hpp"
int main() { return add(2, 3); }
```

**Headers** (`.hpp`) declare; **source** (`.cpp`) defines. Use `#pragma once` or include guards to prevent duplicate definitions.

## Namespaces

Organize names and avoid collisions:

```cpp
namespace graphics {
    class Color { /* ... */ };
}

namespace audio {
    class Color { /* different type */ };
}

int main() {
    graphics::Color c;
}
```

`using namespace std;` in headers is discouraged — it pollutes every file that includes yours.

## Headers vs Modules (C++20+)

Traditional:

```cpp
#include <vector>
#include "mylib.hpp"
```

**Modules** (C++20) improve compile times:

```cpp
import std.vector;  // when available from your std implementation
import mylib;
```

Modules are still rolling out across compilers; `#include` remains universal.

## Fundamental Types and `auto`

```cpp
int count = 42;
double pi = 3.14159;
bool ok = true;
char letter = 'A';

auto name = std::string{"Alice"};  // C++11: deduce type from initializer
auto x = 1 + 2;                    // int
```

`auto` does **not** make C++ dynamically typed — the type is fixed at compile time.

## Uniform Initialization

C++11 introduced brace initialization:

```cpp
int a{5};
std::vector<int> v{1, 2, 3};
Widget w{arg1, arg2};  // calls constructor

// Narrowing is an error with {}
int bad{3.14};  // error in C++11+ (double → int narrows)
```

## `nullptr` Instead of `NULL`

```cpp
void f(int*);
void f(int);   // overload

f(NULL);   // ambiguous — may call f(int)
f(nullptr); // always calls f(int*)
```

## Range-Based `for`

```cpp
std::vector<int> nums{10, 20, 30};
for (int n : nums) {
    std::cout << n << '\n';
}

for (const auto& n : nums) {  // no copy for large types
    // ...
}
```

## Lambdas

Anonymous function objects:

```cpp
std::vector<int> v{3, 1, 4, 1, 5};
std::sort(v.begin(), v.end(), [](int a, int b) {
    return a < b;
});

int threshold = 10;
auto pred = [threshold](int x) { return x > threshold; };  // capture
```

Capture modes: `[=]` by value, `[&]` by reference, `[x, &y]` mixed, `[=, this]` (C++20).

## Error Handling: Exceptions vs Alternatives

```cpp
double divide(double a, double b) {
    if (b == 0.0)
        throw std::invalid_argument("division by zero");
    return a / b;
}

try {
    auto r = divide(1.0, 0.0);
} catch (const std::exception& e) {
    std::cerr << e.what() << '\n';
}
```

Modern alternatives:

- **`std::optional<T>`** — value or "none"
- **`std::expected<T, E>`** (C++23) — value or error
- **Error codes** — common in game engines and C APIs

Choose based on project conventions; exceptions are fine when RAII cleans up stack unwinding.

## `constexpr` and Compile-Time Computation

```cpp
constexpr int square(int n) { return n * n; }

constexpr int val = square(5);  // computed at compile time
static_assert(square(4) == 16);
```

C++20 `consteval` forces compile-time evaluation; C++11 `constexpr` functions can also run at runtime.

## The Standard Library First

Before writing your own dynamic array, use `std::vector`. Before a hash map, use `std::unordered_map`. The STL is:

- **Tested** across millions of projects
- **Optimized** for each platform
- **Documented** on cppreference

Custom code is justified when you need specific allocation strategies, real-time guarantees, or domain-specific layouts.

## Code Style Quick Wins

```cpp
// Prefer
std::unique_ptr<Widget> w = std::make_unique<Widget>();

// Over
Widget* w = new Widget();
// ... many lines ...
delete w;

// Prefer
const std::size_t n = v.size();

// Prefer algorithms
if (std::any_of(v.begin(), v.end(), pred)) { /* ... */ }

// Over manual loop when intent is clearer
```

## Afire Engine in Practice

Afire is written in **C++23** and uses modern idioms consistently — a good codebase to study after reading this chapter.

```cpp
// afire/CMakeLists.txt
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
```

Throughout the engine you will see:

- **`nullptr`** instead of `NULL` — every pointer default-initializes to `nullptr`
- **`enum class`** — `ComponentKind`, `SignalId`, `AssetLoadState` (scoped, no implicit int conversion)
- **`[[nodiscard]]`** — on `MakeUnique`, `GetComponent`, factory functions (ignore-at-your-peril returns)
- **`noexcept`** — on move operations, accessors, and hot-path queries
- **`override` / `final`** — on every virtual override in components and UI controls
- **`= delete`** — on copy for `GameObject`, `GameComponent`, `UniquePtr`
- **Range-for** — iterating `Array<UniquePtr<GameComponent>>` in destructors and update loops
- **Lambdas** — `GameWorld::ForEachGameObject([&](GameObject* o) { ... })`

The engine compiles as a **static library** (`AfireEngine`) plus demo executables — headers in `include/afire/`, sources in `src/afire/`, matching the project layout recommended in the building chapter.

## Chapter Summary

- Modern C++ emphasizes **RAII**, **value semantics**, and the **standard library**
- Know the compilation model: headers, translation units, linking
- Use `auto`, lambdas, `nullptr`, uniform initialization, range-for
- Next: how each standard from C++11 to C++26 built on these ideas

**Next:** [Evolution from C++11 to C++26](02-evolution-cpp11-to-cpp26.md)
