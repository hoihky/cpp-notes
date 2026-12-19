# Chapter 3: Building and Best Practices

Before diving into OOP and templates, set up a **reproducible build** and adopt conventions that scale to large teams.

## Project Layout

```
myproject/
├── CMakeLists.txt
├── include/
│   └── mylib/
│       └── widget.hpp
├── src/
│   ├── widget.cpp
│   └── main.cpp
├── tests/
│   └── test_widget.cpp
└── external/          # optional: FetchContent / submodules
```

- **Headers** in `include/` with namespace-matching paths
- **Implementation** in `src/`
- **Tests** separate from production code

## CMake Quick Start

This chapter covers **conventions** (layout, warnings, testing mindset). For a full cross-platform CMake track — project structure, dependencies, building on Windows/macOS/Linux, and debugging in VS Code or Visual Studio — see the dedicated **CMake** part:

1. [Introduction to CMake](../11-cmake/01-introduction-to-cmake.md)
2. [Creating a Cross-Platform Project](../11-cmake/02-creating-a-cross-platform-project.md)
3. [Dependencies and Modern CMake](../11-cmake/03-dependencies-and-modern-cmake.md)
4. [Building on Windows, macOS, and Linux](../11-cmake/04-building-on-windows-macos-linux.md)
5. [Debugging with CMake and IDEs](../11-cmake/05-debugging-with-cmake-and-ides.md)

Minimal example to verify your toolchain:

```cmake
cmake_minimum_required(VERSION 3.20)
project(MyApp LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
add_executable(app src/main.cpp)
```

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
```

## Compiler Flags

| Flag | Purpose |
|------|---------|
| `-Wall -Wextra -Wpedantic` | Enable warnings |
| `-Werror` | Treat warnings as errors (CI) |
| `-O2` / `-O3` | Optimize release builds |
| `-g` | Debug symbols |
| `-fsanitize=address,undefined` | ASan/UBSan (debug) |

```cmake
if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
  target_compile_options(mylib PRIVATE -Wall -Wextra -Wpedantic)
endif()
```

## The C++ Core Guidelines

Microsoft and ISO contributors maintain [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines):

| Guideline | Meaning |
|-----------|---------|
| I.11 | Never transfer ownership by raw pointer |
| C.21 | Define or `=delete` all special members together |
| F.16 | Pass cheap scalars by value, large objects by const ref |
| ES.20 | Always initialize an object |
| Con.1 | By default, make objects immutable (`const`) |

## Naming Conventions

Pick one style per project and stay consistent:

```cpp
// Types: PascalCase
class HttpClient {};

// Functions / methods: snake_case or camelCase
void process_request();
void processRequest();

// Members: trailing underscore or m_ prefix
class Session {
    std::string id_;
};

// Constants: kPrefix or ALL_CAPS
constexpr int kMaxRetries = 3;
```

## Header Design

```cpp
// widget.hpp
#pragma once

#include <string>
#include <vector>  // include what you use — avoid transitive dependency surprises

class Widget {
public:
    explicit Widget(std::string name);
    const std::string& name() const noexcept { return name_; }

private:
    std::string name_;
};
```

**Rules:**

- `#pragma once` or include guards
- Minimize includes in headers; forward-declare when possible
- Mark small accessors `noexcept` when they cannot throw
- `explicit` on single-argument constructors to block implicit conversions

## `const` Correctness

```cpp
class Buffer {
public:
    std::size_t size() const noexcept { return data_.size(); }
    void append(std::byte b);           // modifies — not const
    std::byte at(std::size_t i) const;  // observers are const
private:
    std::vector<std::byte> data_;
};

void print(const Buffer& b) {  // promise not to modify
    std::println("{}", b.size());
}
```

Const objects may call only const member functions.

## `noexcept` and Exception Specifications

```cpp
void swap(Widget& a, Widget& b) noexcept {
    using std::swap;
    swap(a.name_, b.name_);
}
```

`noexcept` enables optimizations (e.g., `vector` move on grow) and documents failure guarantees.

## Include Order

```cpp
// 1. Matching header
#include "mylib/widget.hpp"

// 2. C system headers
#include <cstdint>

// 3. C++ standard library
#include <vector>
#include <string>

// 4. Other libraries
#include <fmt/core.h>

// 5. Other project headers
#include "mylib/detail/internal.hpp"
```

## Static Analysis and Formatting

- **clang-format** — consistent formatting
- **clang-tidy** — catch bugs, modernize constructs
- **cppcheck** — additional static analysis

```yaml
# .clang-format excerpt
BasedOnStyle: LLVM
IndentWidth: 4
ColumnLimit: 100
```

## Testing

```cpp
// test_widget.cpp with GoogleTest
#include <gtest/gtest.h>
#include "mylib/widget.hpp"

TEST(Widget, StoresName) {
    Widget w{"alpha"};
    EXPECT_EQ(w.name(), "alpha");
}
```

Test **behavior**, not implementation details. Prefer dependency injection over `friend` for test hooks.

## Documentation

```cpp
/// Represents a UI widget with a display name.
/// \throws std::invalid_argument if name is empty
class Widget {
    /// Returns the non-empty display name.
    const std::string& name() const noexcept;
};
```

Use Doxygen or similar; document invariants and thread safety.

## Afire Engine in Practice

Afire follows the conventions from this chapter in its repository layout and build:

**Project structure:**

```
afire/
  include/afire/     # public headers (IGame.hpp, ecs/, render/, ui/)
  src/afire/         # implementation (.cpp)
  assets/            # textures, audio, shaders
  CMakeLists.txt     # single top-level build
```

**Warnings enabled per compiler** — the same MSVC vs GCC/Clang split taught here:

```cmake
# afire/CMakeLists.txt
if (MSVC)
    target_compile_options(AfireEngine PRIVATE /W4 /permissive-)
else ()
    target_compile_options(AfireEngine PRIVATE
        -Wall -Wextra -Wpedantic
        -Wno-missing-field-initializers)
endif ()
```

**Feature options** gate optional modules without `#ifdef` soup in source:

```cmake
option(AFIRE_BUILD_TESTS "Build Afire unit tests (GoogleTest)" OFF)
option(AFIRE_BUILD_EDITOR "Compile editor module" OFF)
option(SPARK_ENABLE_IMGUI "Build Dear ImGui backend" ON)
```

**Documentation in headers** — Afire uses block comments on public APIs (`/** Game contract — implement IGame */`), documenting lifecycle, thread safety, and ownership expectations directly above classes like `GameWorldAssetLoader` and `IGame`.

**Dependency injection** — games implement `IGame`; the engine never includes demo headers. Tests can stub `IEngineContext` without linking GLFW or Vulkan.

## Chapter Summary

- Use **CMake** (or equivalent) with explicit `CMAKE_CXX_STANDARD`
- Enable warnings; follow **Core Guidelines**
- Design headers for minimal coupling; initialize everything
- Automate format, lint, and tests in CI

**Next:** [Introduction to CMake](../11-cmake/01-introduction-to-cmake.md) — then [Classes and Encapsulation](../2-oop/01-classes-and-encapsulation.md)
