# Chapter: Introduction to CMake

**CMake** is the de facto build system generator for cross-platform C++ projects. You describe your project once in `CMakeLists.txt` files; CMake generates native build files for **Ninja**, **Make**, **Visual Studio**, **Xcode**, and more.

## The Problem CMake Solves

Without CMake, each platform needs its own build configuration:

| Platform | Native build system |
|----------|---------------------|
| Linux | Makefiles, Ninja |
| macOS | Xcode projects, Ninja |
| Windows | Visual Studio `.sln`, MSBuild |

Maintaining three project files by hand does not scale. CMake is a **meta-build system**:

```mermaid
flowchart LR
    CMake[CMakeLists.txt] --> Gen[cmake configure]
    Gen --> Ninja[Ninja files]
    Gen --> VS[Visual Studio solution]
    Gen --> Xcode[Xcode project]
    Ninja --> Bin[Executable / Library]
    VS --> Bin
    Xcode --> Bin
```

## Install CMake

### Windows

- [cmake.org/download](https://cmake.org/download/) — MSI installer
- Or: `winget install Kitware.CMake`
- Add **CMake** and **Visual Studio Build Tools** (or full VS) to PATH

### macOS

```bash
brew install cmake ninja
xcode-select --install   # Apple Clang + SDK
```

### Linux (Debian/Ubuntu)

```bash
sudo apt update
sudo apt install cmake ninja-build build-essential gdb
```

Verify:

```bash
cmake --version    # 3.20+ recommended, 3.28+ ideal
ninja --version
```

## Core Concepts

| Term | Meaning |
|------|---------|
| **Project** | Top-level `project(MyApp)` declaration |
| **Target** | Executable or library CMake builds (`add_executable`, `add_library`) |
| **Source files** | `.cpp` files compiled into a target |
| **Include directories** | Where `#include "..."` searches |
| **Link libraries** | Other targets or system libs linked together |
| **Generator** | Backend CMake produces (`-G Ninja`, `-G "Visual Studio 17 2022"`) |
| **Build tree** | Out-of-source directory (`build/`) with generated files |
| **Install** | Copy artifacts to `bin/`, `lib/`, `include/` prefix |

## Minimal Example

**Project layout:**

```
hello_cmake/
├── CMakeLists.txt
└── main.cpp
```

**CMakeLists.txt:**

```cmake
cmake_minimum_required(VERSION 3.20)
project(HelloCMake VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(hello main.cpp)
```

**main.cpp:**

```cpp
#include <iostream>

int main() {
    std::cout << "Hello from CMake!\n";
    return 0;
}
```

## Configure and Build (All Platforms)

Always prefer **out-of-source** builds — never run `cmake` inside your source tree.

```bash
cd hello_cmake
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/hello          # Linux / macOS
# build\hello.exe      # Windows
```

| Step | What happens |
|------|----------------|
| `cmake -B build` | **Configure** — read CMakeLists, detect compiler, write build files |
| `cmake --build build` | **Compile and link** |
| `./build/hello` | **Run** the executable |

## Build Types

| Type | Optimization | Debug symbols |
|------|--------------|---------------|
| `Debug` | `-O0` | Yes — for debugging |
| `Release` | `-O3` | No |
| `RelWithDebInfo` | Optimized + symbols | Common for profiling |
| `MinSizeRel` | Size optimization | Rare |

Single-config generators (Ninja, Makefiles):

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Debug
```

Multi-config generators (Visual Studio, Xcode):

```bash
cmake -B build -G "Visual Studio 17 2022"
cmake --build build --config Debug
```

## CMake GUI and Presets

**cmake-gui** — visual configure (Windows/macOS/Linux).

**CMake Presets** (CMake 3.19+) — shareable configure profiles in `CMakePresets.json`:

```json
{
  "version": 6,
  "configurePresets": [
    {
      "name": "dev",
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/build",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Debug",
        "CMAKE_CXX_STANDARD": "20"
      }
    }
  ]
}
```

```bash
cmake --preset dev
cmake --build --preset dev
```

## Modern CMake Philosophy (3.0+)

**Old CMake (avoid):**

```cmake
include_directories(include)           # global — affects everything
link_directories(/usr/local/lib)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall")
```

**Modern CMake (target-based):**

```cmake
target_include_directories(mylib PUBLIC include)
target_link_libraries(app PRIVATE mylib)
target_compile_options(mylib PRIVATE -Wall -Wextra)
```

Properties attach to **targets** — transitive, documented, and IDE-friendly.

## CMake vs Alternatives

| Tool | Notes |
|------|-------|
| **CMake** | Industry standard; best IDE integration |
| **Meson** | Fast, simple syntax; growing adoption |
| **Bazel** | Large monorepos (Google) |
| **xmake** | Lua-based; popular in China |
| **Plain Makefile** | Fine for tiny projects; poor on Windows |

This tutorial uses **CMake** because it is the most common in open source and enterprise C++.

## Common Commands Cheat Sheet

```bash
cmake -B build                          # configure
cmake -B build -DCMAKE_BUILD_TYPE=Debug # debug build
cmake --build build                     # compile
cmake --build build -j 8                # parallel (Make/Ninja)
cmake --build build --target clean      # clean
cmake --install build --prefix dist     # install to dist/
cmake -B build -LAH                     # list all cache variables
rm -rf build                            # wipe build tree
```

## Spark Engine in Practice

Spark's top-level `CMakeLists.txt` is a real introduction-to-CMake example:

```cmake
cmake_minimum_required(VERSION 3.28)
project(Spark LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
```

Key targets:

| Target | Type | Role |
|--------|------|------|
| `SparkEngine` | `STATIC` or `SHARED` library | Core engine |
| `SparkDemo` | executable | Sample games |
| `SparkShaders` | custom target | SPIR-V build step |

Configure and build exactly as this chapter teaches:

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
./build/SparkDemo
```

Spark uses **out-of-source** `build/` exclusively — never in-tree builds. `CMAKE_EXPORT_COMPILE_COMMANDS ON` generates `compile_commands.json` for IDE navigation.

## Chapter Summary

- CMake generates **native** build files from `CMakeLists.txt`
- Use **out-of-source** `build/` directories
- Learn **targets** (`add_executable`, `add_library`) — not global flags
- Install CMake 3.20+, a compiler, and **Ninja** for fast builds

**Next:** [Creating a Cross-Platform Project](02-creating-a-cross-platform-project.md)
