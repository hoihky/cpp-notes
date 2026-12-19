# Chapter: Building on Windows, macOS, and Linux

This chapter shows **concrete commands** to configure and build the same CMake project on all three major desktop platforms.

## Prerequisites by Platform

| Platform | Compiler | Build tool | CMake generator |
|----------|----------|------------|-----------------|
| **Windows** | MSVC (VS 2022) or Clang-CL | MSBuild or Ninja | `Visual Studio 17 2022` or `Ninja` |
| **macOS** | Apple Clang (Xcode) | Ninja or Xcode | `Ninja` or `Xcode` |
| **Linux** | GCC or Clang | Ninja | `Ninja` |

Install **Ninja** everywhere for the fastest iteration:

```bash
# Windows: winget install Ninja-build.Ninja
# macOS:   brew install ninja
# Linux:   sudo apt install ninja-build
```

## Universal Workflow

```bash
# 1. Clone / create project
cd calc_app

# 2. Configure (once per build type / option change)
cmake -B build <platform-specific options>

# 3. Build
cmake --build build <platform-specific options>

# 4. Run
./build/bin/calc_app        # Unix (if OUTPUT_DIRECTORY set)
build\Debug\calc_app.exe    # Windows VS multi-config
```

## Linux (GCC + Ninja)

```bash
sudo apt install build-essential cmake ninja-build gdb

cmake -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CXX_COMPILER=g++

cmake --build build -j$(nproc)
./build/calc_app

# Debug
cmake -B build-debug -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build-debug
```

### Common Linux Issues

| Issue | Fix |
|-------|-----|
| `CMAKE_CXX_COMPILER not set` | `sudo apt install g++` |
| Missing headers | `sudo apt install libfoo-dev` |
| Wrong libstdc++ | Match compiler and `-stdlib` |

## macOS (Apple Clang + Ninja)

```bash
xcode-select --install
brew install cmake ninja

cmake -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_OSX_ARCHITECTURES="arm64"   # or x86_64 for Intel Mac

cmake --build build
./build/calc_app
```

### Universal Binary (Apple Silicon + Intel)

```bash
cmake -B build -G Ninja \
  -DCMAKE_OSX_ARCHITECTURES="arm64;x86_64"
```

### Xcode Generator (IDE on macOS)

```bash
cmake -B build-xcode -G Xcode
open build-xcode/CalcApp.xcodeproj
# Build and run from Xcode (⌘R)
```

## Windows (Visual Studio + MSVC)

### Option A: Visual Studio Generator (IDE workflow)

```powershell
cmake -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Debug
.\build\Debug\calc_app.exe
```

Open `build\CalcApp.sln` in Visual Studio for GUI build/debug.

### Option B: Ninja + MSVC (fast command line)

Open **"x64 Native Tools Command Prompt for VS 2022"** (sets `cl.exe` in PATH):

```powershell
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
.\build\calc_app.exe
```

### Option C: Clang on Windows

```powershell
cmake -B build -G Ninja `
  -DCMAKE_C_COMPILER=clang-cl `
  -DCMAKE_CXX_COMPILER=clang-cl
cmake --build build
```

## Single- vs Multi-Config Generators

```mermaid
flowchart TB
    subgraph Single["Single-config: Ninja, Makefiles"]
        S1["-DCMAKE_BUILD_TYPE=Debug"]
        S2["build/ has one config"]
    end

    subgraph Multi["Multi-config: Visual Studio, Xcode"]
        M1["No BUILD_TYPE at configure"]
        M2["--config Debug at build time"]
        M3["build/Debug/ and build/Release/"]
    end
```

| Generator | Set build type at |
|-----------|-------------------|
| Ninja | Configure: `-DCMAKE_BUILD_TYPE=...` |
| Visual Studio | Build: `--config Debug` |

## CI/CD Example (GitHub Actions)

**.github/workflows/build.yml:**

```yaml
name: CI
on: [push, pull_request]

jobs:
  build:
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4

      - name: Configure
        run: cmake -B build -DCMAKE_BUILD_TYPE=Release

      - name: Build
        run: cmake --build build --config Release

      - name: Test
        run: ctest --test-dir build -C Release --output-on-failure
```

Windows matrix row needs `-C Release` for multi-config generators; Ninja on Windows can use single-config.

## Cross-Compilation (Overview)

Build on host A for target B (e.g. Linux → embedded ARM):

```bash
cmake -B build-arm \
  -DCMAKE_SYSTEM_NAME=Linux \
  -DCMAKE_SYSTEM_PROCESSOR=arm \
  -DCMAKE_C_COMPILER=arm-linux-gnueabihf-gcc \
  -DCMAKE_CXX_COMPILER=arm-linux-gnueabihf-g++
```

Use official toolchain files from SDK vendors when available.

## Reproducible Builds

1. Pin CMake version in CI (`cmake-actions/setup-cmake`)
2. Pin dependency versions (`FetchContent` tags, vcpkg baseline)
3. Commit `CMakePresets.json` and `vcpkg.json`
4. Use **same generator** locally and in CI when possible

## Cleaning and Reconfiguring

```bash
# Full wipe
rm -rf build

# Reconfigure after CMakeLists change
cmake -B build

# Verbose build (see exact compile lines)
cmake --build build --verbose
# MSVC: cmake --build build -- /v:diag
```

## Afire Engine in Practice

Afire's `CMakeLists.txt` handles all three platforms from one file:

**Apple vs Windows vs Linux audio backends:**

```cmake
if (APPLE)
    list(APPEND AFIRE_ENGINE_SOURCES src/afire/audio/SoundOutputApple.cpp)
elseif (WIN32)
    list(APPEND AFIRE_ENGINE_SOURCES src/afire/audio/SoundOutputWin32.cpp)
else ()
    list(APPEND AFIRE_ENGINE_SOURCES src/afire/audio/SoundOutputNull.cpp)
endif ()
```

**Static vs shared library:**

```cmake
option(AFIRE_BUILD_ENGINE_SHARED "Build as shared library" OFF)
if (AFIRE_BUILD_ENGINE_SHARED)
    add_library(AfireEngine SHARED ${AFIRE_ENGINE_SOURCES})
else ()
    add_library(AfireEngine STATIC ${AFIRE_ENGINE_SOURCES})
endif ()
```

**Platform-specific link libraries:**

```cmake
if (APPLE)
    target_link_libraries(AfireEngine PRIVATE
        "-framework Cocoa" "-framework IOKit" ...)
elseif (WIN32)
    target_link_libraries(AfireDemo PRIVATE ole32 uuid)
endif ()
target_link_libraries(AfireEngine PRIVATE glfw Vulkan::Vulkan)
```

**Compiler-specific warnings** — `/W4 /permissive-` on MSVC, `-Wall -Wextra -Wpedantic` on Clang/GCC.

Build on macOS with Ninja + `CMAKE_BUILD_TYPE=Debug`; on Windows with Visual Studio generator and `--config Release` — same `CMakeLists.txt`, different generators.

## Chapter Summary

- **Linux/macOS:** Ninja + `-DCMAKE_BUILD_TYPE=...`
- **Windows:** Visual Studio solution **or** Ninja from Developer Command Prompt
- Multi-config (VS/Xcode) uses `--config Debug|Release`
- Automate all three platforms in CI with the same CMakeLists

**Next:** [Debugging with CMake and IDEs](05-debugging-with-cmake-and-ides.md)
