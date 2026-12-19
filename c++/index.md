# Modern C++ — From C++11 to C++26

A comprehensive tutorial for developers who want to master **modern C++**: object-oriented design, the C++ object model, move semantics, smart pointers, the standard library, templates, concurrency, design patterns, and data structure implementations.

## Who This Tutorial Is For

- Programmers coming from C, Java, C#, or older C++ (pre-C++11)
- Students learning systems programming and software engineering
- Engineers preparing for code reviews, interviews, or large C++ codebases

## Prerequisites

- Basic programming concepts (variables, functions, control flow)
- Familiarity with any compiled language helps
- A C++17-or-later compiler (GCC 13+, Clang 17+, MSVC 19.3x+ recommended for C++20/23 features)

## What You Will Learn

| Part | Chapters | Topics |
|------|----------|--------|
| **Foundations** | 3 | Modern C++ philosophy, C++11→C++26 evolution, toolchain |
| **CMake** | 5 | Cross-platform projects, dependencies, build, debug |
| **OOP** | 4 | Classes, inheritance, interfaces, Rule of Zero/Five/Six |
| **Object Model** | 4 | Memory layout, vtables, lifetime, RTTI |
| **Move Semantics** | 3 | Value categories, move operations, perfect forwarding |
| **Smart Pointers** | 2 | `unique_ptr`, `shared_ptr`, `weak_ptr`, RAII |
| **Standard Library** | 6 | Containers, algorithms, ranges, utilities, strings, chrono |
| **Templates** | 5 | Functions, classes, concepts, variadics, metaprogramming |
| **Concurrency** | 4 | Threads, synchronization, atomics, coroutines, execution |
| **Design Patterns** | 4 | Creational, structural, behavioral, modern idioms |
| **Data Structures** | 6 | Arrays, lists, stacks, queues, trees, hash tables, graphs |

## The Modern C++ Mindset

```mermaid
flowchart TB
    subgraph Old["Pre-C++11 habits"]
        Raw[Raw new/delete]
        Macros[Macros everywhere]
        CStyle[C-style casts]
    end

    subgraph Modern["Modern C++"]
        RAII[RAII + smart pointers]
        STL[Standard library first]
        TypeSafe[Type-safe abstractions]
        ZeroCost[Zero-overhead principle]
    end

    Old --> Modern
```

**Core principles:**

1. **RAII** — Resource Acquisition Is Initialization; tie resources to object lifetime
2. **Value semantics** — Prefer copying/moving values over manual memory
3. **Const correctness** — `const` documents intent and enables optimization
4. **Express intent** — Use language and library features instead of reinventing
5. **Zero-overhead abstraction** — What you don't use, you don't pay for

## Compiler Standards Flags

```bash
# GCC / Clang
g++ -std=c++23 -Wall -Wextra -pedantic main.cpp

# MSVC
cl /std:c++latest /W4 main.cpp
```

Use `-std=c++26` or `/std:c++latest` when your compiler supports draft C++26 features.

## Learning Path

Read chapters in order within each part. Cross-references link related topics.

1. [Introduction to Modern C++](1-foundations/01-introduction-to-modern-cpp.md)
2. [C++11 through C++26](1-foundations/02-evolution-cpp11-to-cpp26.md)
3. [Building and Best Practices](1-foundations/03-building-and-best-practices.md)
4. **[CMake — cross-platform build](11-cmake/01-introduction-to-cmake.md)** (recommended early)
5. Continue through **OOP** → **Object Model** → … → **Data Structures**

### Full curriculum

| Part | Start here |
|------|------------|
| Foundations | [01 Introduction](1-foundations/01-introduction-to-modern-cpp.md) |
| CMake | [01 Introduction to CMake](11-cmake/01-introduction-to-cmake.md) |
| OOP | [01 Classes](2-oop/01-classes-and-encapsulation.md) |
| Object Model | [01 Memory Layout](3-object-model/01-memory-layout-and-objects.md) |
| Move Semantics | [01 Value Categories](4-move-semantics/01-value-categories.md) |
| Smart Pointers | [01 unique/shared/weak](5-smart-pointers/01-unique-shared-weak.md) |
| Standard Library | [01 Containers](7-std-library/01-containers-overview.md) |
| Templates | [01 Fundamentals](6-templates/01-template-fundamentals.md) |
| Concurrency | [01 Threads](10-concurrency/01-threads-futures-async.md) |
| Design Patterns | [01 Creational](9-design-patterns/01-creational-patterns.md) |
| Data Structures | [01 Arrays](8-data-structures/01-arrays-and-dynamic-arrays.md) |

### CMake Track (detailed)

| # | Chapter |
|---|---------|
| 1 | [Introduction to CMake](11-cmake/01-introduction-to-cmake.md) |
| 2 | [Creating a Cross-Platform Project](11-cmake/02-creating-a-cross-platform-project.md) |
| 3 | [Dependencies and Modern CMake](11-cmake/03-dependencies-and-modern-cmake.md) |
| 4 | [Building on Windows, macOS, and Linux](11-cmake/04-building-on-windows-macos-linux.md) |
| 5 | [Debugging with CMake and IDEs](11-cmake/05-debugging-with-cmake-and-ides.md) |

## Afire Engine Examples

> **Name change (19 Dec 2026):** The reference game engine was renamed from **Spark** to **Afire**. Source: [github.com/hoihky/AfireGame](https://github.com/hoihky/AfireGame).

Many chapters include an **Afire Engine in Practice** section that connects each concept to real code from **[Afire](https://github.com/hoihky/AfireGame)** — a C++23 cross-platform game engine with ECS, Vulkan rendering, and custom STL-like containers (`UniquePtr`, `Array`, `HashMap`). Reading Afire source alongside these notes shows how ownership, templates, and design patterns appear in production game code.

**Coverage:** Afire examples appear in all major chapters — foundations through CMake — including linked lists, atomics, coroutines (as contrast), trees, graphs, and STL topics.

## Reference Books & Resources

- *Effective Modern C++* — Scott Meyers (C++11/14)
- *A Tour of C++* — Bjarne Stroustrup
- [cppreference.com](https://en.cppreference.com/) — authoritative API reference
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) — best practices

Let's begin with [Introduction to Modern C++](1-foundations/01-introduction-to-modern-cpp.md).
