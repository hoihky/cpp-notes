# Chapter: Creating a Cross-Platform Project

This chapter walks through building a **realistic multi-file C++ project** with a static library, executable, tests, and headers — all from CMake, on any OS.

## Target Project Structure

```
calc_app/
├── CMakeLists.txt
├── cmake/
│   └── CompilerWarnings.cmake
├── include/
│   └── calc/
│       ├── calculator.hpp
│       └── export.hpp
├── src/
│   ├── calculator.cpp
│   └── main.cpp
└── tests/
    ├── CMakeLists.txt
    └── test_calculator.cpp
```

Design goals:

- Public API headers in `include/calc/`
- Implementation hidden in `src/`
- Reusable `calc` **library** + `calc_app` **executable**
- Optional **tests** subdirectory

## Root CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.20)

project(CalcApp
    VERSION 1.0.0
    DESCRIPTION "Cross-platform calculator demo"
    LANGUAGES CXX
)

# C++ standard for entire project
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Export compile_commands.json for clangd / IDE
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Library
add_library(calc STATIC
    src/calculator.cpp
)
target_include_directories(calc
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
)

# Warnings module (see below)
list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")
include(CompilerWarnings)
set_project_warnings(calc)

# Executable
add_executable(calc_app src/main.cpp)
target_link_libraries(calc_app PRIVATE calc)

# Tests (optional)
option(CALC_BUILD_TESTS "Build unit tests" ON)
if(CALC_BUILD_TESTS)
    enable_testing()
    add_subdirectory(tests)
endif()
```

### Generator Expressions

`$<BUILD_INTERFACE:...>` vs `$<INSTALL_INTERFACE:...>` — different include paths when building in-tree vs after `cmake --install`.

## Compiler Warnings Module

**cmake/CompilerWarnings.cmake:**

```cmake
function(set_project_warnings target)
    if(MSVC)
        target_compile_options(${target} PRIVATE /W4 /permissive-)
    else()
        target_compile_options(${target} PRIVATE
            -Wall -Wextra -Wpedantic -Wconversion
        )
    endif()
endfunction()
```

`MSVC` is true on Windows with Visual Studio; `else()` covers GCC and Clang.

## Library Header and Source

**include/calc/calculator.hpp:**

```cpp
#pragma once

namespace calc {

class Calculator {
public:
    int add(int a, int b) const noexcept;
    int subtract(int a, int b) const noexcept;
};

}  // namespace calc
```

**src/calculator.cpp:**

```cpp
#include "calc/calculator.hpp"

namespace calc {

int Calculator::add(int a, int b) const noexcept { return a + b; }
int Calculator::subtract(int a, int b) const noexcept { return a - b; }

}  // namespace calc
```

**src/main.cpp:**

```cpp
#include <iostream>
#include "calc/calculator.hpp"

int main() {
    calc::Calculator c;
    std::cout << "3 + 4 = " << c.add(3, 4) << '\n';
    return 0;
}
```

## Tests Subdirectory

**tests/CMakeLists.txt:**

```cmake
# Option A: simple executable test (no framework)
add_executable(test_calculator test_calculator.cpp)
target_link_libraries(test_calculator PRIVATE calc)
add_test(NAME calculator COMMAND test_calculator)
```

**tests/test_calculator.cpp:**

```cpp
#include "calc/calculator.hpp"
#include <cassert>

int main() {
    calc::Calculator c;
    assert(c.add(2, 3) == 5);
    assert(c.subtract(10, 4) == 6);
    return 0;
}
```

Run tests:

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
ctest --test-dir build --output-on-failure
```

### GoogleTest (Optional)

```cmake
include(FetchContent)
FetchContent_Declare(
    googletest
    URL https://github.com/google/googletest/archive/refs/tags/v1.14.0.zip
)
set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(googletest)

add_executable(test_calculator_gtest test_calculator_gtest.cpp)
target_link_libraries(test_calculator_gtest PRIVATE calc GTest::gtest_main)
add_test(NAME calculator_gtest COMMAND test_calculator_gtest)
```

## STATIC vs SHARED Libraries

```cmake
add_library(calc STATIC ...)   # .a / .lib — linked into executable
add_library(calc SHARED ...)   # .so / .dll — loaded at runtime
```

| Type | Pros | Cons |
|------|------|------|
| `STATIC` | Simple deployment; no DLL hell | Larger binaries; no runtime plugin swap |
| `SHARED` | Smaller exe; shared across apps | Need DLL on PATH (Windows) |

On Windows shared libs need `__declspec(dllexport)` — use `GENERATE_EXPORT_HEADER` or stick with `STATIC` while learning.

## Header-Only Library Variant

```cmake
add_library(json INTERFACE)
target_include_directories(json INTERFACE include)
# No .cpp — consumers #include headers only
target_link_libraries(app PRIVATE json)
```

## File Organization Rules

1. **One logical module** → one `add_library` target
2. **Include path** = `#include "calc/foo.hpp"` matches `include/calc/foo.hpp`
3. **Never** `GLOB` sources in production CMake without careful CI (new files may be missed until reconfigure)
4. **Explicit** source lists document what compiles

```cmake
# Acceptable for prototypes; re-run cmake when files change
file(GLOB_RECURSE SOURCES CONFIGURE_DEPENDS src/*.cpp)
add_library(calc ${SOURCES})
```

`CONFIGURE_DEPENDS` (CMake 3.12+) auto-reconfigures when globs change.

## Version and Config Header (Optional)

```cmake
configure_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/include/calc/version.hpp.in"
    "${CMAKE_CURRENT_BINARY_DIR}/include/calc/version.hpp"
)
target_include_directories(calc PUBLIC
    ${CMAKE_CURRENT_BINARY_DIR}/include
)
```

**version.hpp.in:**

```cpp
#pragma once
#define CALC_VERSION_MAJOR @CalcApp_VERSION_MAJOR@
#define CALC_VERSION_MINOR @CalcApp_VERSION_MINOR@
```

## Install Rules

```cmake
include(GNUInstallDirs)

install(TARGETS calc calc_app
    EXPORT CalcTargets
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
)
install(DIRECTORY include/ DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})
install(EXPORT CalcTargets
    FILE CalcTargets.cmake
    NAMESPACE calc::
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/CalcApp
)
```

```bash
cmake --install build --prefix ./dist
```

Other projects can `find_package(CalcApp)` after install.

## Spark Engine in Practice

Spark mirrors the multi-target project structure from this chapter:

```
spark/
  include/spark/          # PUBLIC headers
  src/spark/              # PRIVATE sources
  assets/                 # runtime data
  CMakeLists.txt
```

**Library + executable:**

```cmake
add_library(SparkEngine STATIC ${SPARK_ENGINE_SOURCES})
add_executable(SparkDemo ${SPARK_DEMO_SOURCES})
target_link_libraries(SparkDemo PRIVATE SparkEngine)
```

**Include directories with visibility:**

```cmake
target_include_directories(SparkEngine PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/include
    ${CMAKE_CURRENT_BINARY_DIR}/include
    PRIVATE ${SPARK_STB_DIR})
```

**Generated config header:**

```cmake
configure_file(
    ${CMAKE_SOURCE_DIR}/include/spark/config.hpp.in
    ${CMAKE_BINARY_DIR}/include/spark/config.hpp)
```

**Custom build step for shaders** — `add_custom_command` compiles GLSL to SPIR-V; `add_custom_target(SparkShaders)` groups the outputs; `add_dependencies(SparkEngine SparkShaders)` ensures shaders build first.

**Tests** (optional) — `cmake/SparkTests.cmake` uses `enable_testing()` + GoogleTest via `FetchContent`, gated by `SPARK_BUILD_TESTS`.

## Chapter Summary

- Split **headers** (`include/`), **sources** (`src/`), **tests** (`tests/`)
- `add_library` + `add_executable` + `target_link_libraries(PRIVATE/PUBLIC)`
- Use `MSVC` vs `else()` for portable compiler flags
- `enable_testing()` + `add_test()` + `ctest` for CI

**Next:** [Dependencies and Modern CMake](03-dependencies-and-modern-cmake.md)
