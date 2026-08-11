# Chapter: Dependencies and Modern CMake

Real projects depend on **third-party libraries** (fmt, Boost, OpenSSL, SDL). Modern CMake manages dependencies with **targets**, `find_package`, and `FetchContent`.

## PUBLIC, PRIVATE, INTERFACE

```cmake
target_link_libraries(calc_app PRIVATE calc)
target_include_directories(calc PUBLIC include)
```

| Keyword | Meaning |
|---------|---------|
| `PRIVATE` | Used only when building this target |
| `INTERFACE` | Used only by **consumers** of this target (header-only) |
| `PUBLIC` | Both this target and its consumers |

```mermaid
flowchart LR
    App[calc_app] -->|PRIVATE| Lib[calc]
    Lib -->|PUBLIC| Std[std::filesystem via cxx_std_20]
```

If `calc` links `PUBLIC` to `SomeLib`, anything linking `calc` automatically links `SomeLib`.

## Imported Targets

System packages expose **imported targets**:

```cmake
find_package(Threads REQUIRED)
target_link_libraries(calc_app PRIVATE Threads::Threads)

find_package(OpenSSL REQUIRED)
target_link_libraries(net_client PRIVATE OpenSSL::SSL OpenSSL::Crypto)
```

Always prefer `OpenSSL::SSL` over raw `-lssl` — includes and defines propagate correctly.

## find_package

Two common modes:

### Config Mode (preferred)

Package ships `FooConfig.cmake`:

```cmake
find_package(fmt CONFIG REQUIRED)
target_link_libraries(calc_app PRIVATE fmt::fmt)
```

Install fmt via vcpkg, Conan, or system package manager first.

### Module Mode

CMake ships `FindXXX.cmake` or you write one:

```cmake
find_package(ZLIB REQUIRED)
target_link_libraries(app PRIVATE ZLIB::ZLIB)
```

## FetchContent — Vendor Source at Configure Time

Download and add dependency **inside your build** — no system install required:

```cmake
include(FetchContent)

FetchContent_Declare(
    fmt
    GIT_REPOSITORY https://github.com/fmtlib/fmt.git
    GIT_TAG        10.2.1
)

FetchContent_MakeAvailable(fmt)

add_executable(demo src/main.cpp)
target_link_libraries(demo PRIVATE fmt::fmt)
```

```mermaid
flowchart TB
    Configure[cmake configure] --> Fetch[Download fmt]
    Fetch --> Add[add_subdirectory fmt]
    Add --> Build[Build demo + fmt together]
```

**When to use FetchContent:**

- Header-only or small libs
- Pin exact Git tag for reproducibility
- CI without preinstalled packages

**When to use system / vcpkg:**

- Large deps (Boost, Qt)
- Shared system libraries on Linux distros

## CPM.cmake (Popular Wrapper)

[CPM.cmake](https://github.com/cpm-cmake/CPM.cmake) simplifies FetchContent:

```cmake
include(cpm.cmake)
CPMAddPackage("gh:fmtlib/fmt#10.2.1")
target_link_libraries(demo PRIVATE fmt::fmt)
```

## Package Managers Overview

| Manager | Platform | Notes |
|---------|----------|-------|
| **vcpkg** | Win/Mac/Linux | Microsoft; `vcpkg.json` manifest |
| **Conan** | Cross-platform | Python-based; good for enterprises |
| **Homebrew** | macOS/Linux | `brew install fmt` |
| **apt** | Debian/Ubuntu | `libfmt-dev` |
| **vcpkg + CMake** | | `cmake -B build -DCMAKE_TOOLCHAIN_FILE=...` |

### vcpkg Manifest Example

**vcpkg.json:**

```json
{
  "dependencies": ["fmt", "gtest"]
}
```

```bash
cmake -B build -DCMAKE_TOOLCHAIN_FILE=$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake
cmake --build build
```

## target_compile_features

Prefer over manual `-std=c++20`:

```cmake
target_compile_features(calc PUBLIC cxx_std_20)
```

Propagates requirement to dependents.

## Interface Libraries for Headers-Only Deps

```cmake
add_library(project_options INTERFACE)
target_compile_options(project_options INTERFACE
    $<$<CXX_COMPILER_ID:MSVC>:/W4>
    $<$<NOT:$<CXX_COMPILER_ID:MSVC>>:-Wall -Wextra>
)

add_library(project_warnings INTERFACE)
# ...

target_link_libraries(calc PRIVATE project_options project_warnings)
```

Pattern from many professional templates (e.g. `cpp-best-practices`).

## Conditional Compilation

```cmake
option(CALC_ENABLE_LOGGING "Enable logging" ON)
if(CALC_ENABLE_LOGGING)
    target_compile_definitions(calc PUBLIC CALC_ENABLE_LOGGING=1)
endif()
```

```cpp
#ifdef CALC_ENABLE_LOGGING
#include <iostream>
#define LOG(x) std::cerr << x << '\n'
#else
#define LOG(x)
#endif
```

## Cross-Platform Path and RPATH

```cmake
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)
```

Linux/macOS shared libs — set RPATH so executables find `.so` next to binary:

```cmake
set(CMAKE_INSTALL_RPATH "$ORIGIN/../lib")
```

Windows puts DLLs next to `.exe` or on PATH.

## Toolchain Files

Cross-compile or pin compiler:

**cmake/toolchains/clang.cmake:**

```cmake
set(CMAKE_C_COMPILER clang)
set(CMAKE_CXX_COMPILER clang++)
set(CMAKE_CXX_FLAGS_INIT "-stdlib=libc++")
```

```bash
cmake -B build -DCMAKE_TOOLCHAIN_FILE=cmake/toolchains/clang.cmake
```

## Presets for Dependencies

**CMakePresets.json** with vcpkg:

```json
{
  "configurePresets": [
    {
      "name": "vcpkg",
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/build",
      "cacheVariables": {
        "CMAKE_TOOLCHAIN_FILE": "$env{VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake"
      }
    }
  ]
}
```

## Anti-Patterns to Avoid

```cmake
# BAD — global pollution
include_directories(${OPENSSL_INCLUDE_DIR})
link_libraries(ssl crypto)

# GOOD
target_link_libraries(app PRIVATE OpenSSL::SSL)

# BAD — manual -pthread on Linux only
set(CMAKE_CXX_FLAGS "-pthread")

# GOOD
find_package(Threads REQUIRED)
target_link_libraries(app PRIVATE Threads::Threads)
```

## Spark Engine in Practice

Spark's root `CMakeLists.txt` is a real-world application of modern CMake from this chapter:

**`FetchContent` for dependencies** — GLFW is downloaded at configure time, no system install required:

```cmake
include(FetchContent)
FetchContent_Declare(glfw
    GIT_REPOSITORY https://github.com/glfw/glfw.git
    GIT_TAG 3.4)
FetchContent_MakeAvailable(glfw)
```

**`find_package` for system libs** — Vulkan is required on the host:

```cmake
find_package(Vulkan REQUIRED)
```

**Imported targets, not raw flags**:

```cmake
target_link_libraries(SparkEngine PRIVATE glfw Vulkan::Vulkan)
```

**`target_include_directories` with visibility**:

```cmake
target_include_directories(SparkEngine
    PUBLIC  $<BUILD_INTERFACE:${CMAKE_SOURCE_DIR}/include>
    PRIVATE ${CMAKE_SOURCE_DIR}/src)
```

`PUBLIC` propagates include paths to `SparkDemo` and tests; `PRIVATE` keeps internal sources hidden.

**Feature options**:

```cmake
option(SPARK_ENABLE_IMGUI "Build Dear ImGui backend" ON)
option(SPARK_BUILD_TESTS "Build unit tests" OFF)
```

**Platform-conditional sources** — different audio backends per OS are selected with `if(APPLE)` / `elseif(WIN32)` blocks, keeping one `CMakeLists.txt` cross-platform.

**`CMAKE_EXPORT_COMPILE_COMMANDS ON`** — generates `compile_commands.json` for clangd and IDE navigation — the workflow from the debugging chapter.

This is the same target-based, transitive-dependency model taught here — applied to a C++23 engine with shaders, optional ImGui, and GoogleTest via `cmake/SparkTests.cmake`.

## Chapter Summary

- Link with `target_link_libraries` and visibility `PUBLIC`/`PRIVATE`/`INTERFACE`
- `find_package` for installed libs; `FetchContent` / vcpkg for reproducible deps
- Use **imported targets** (`fmt::fmt`) not raw flags
- Toolchain files and presets standardize team and CI builds

**Next:** [Building on Windows, macOS, and Linux](04-building-on-windows-macos-linux.md)
