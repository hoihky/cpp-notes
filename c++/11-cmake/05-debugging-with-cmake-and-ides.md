# Chapter: Debugging with CMake and IDEs

Building is half the job — **debugging** requires **Debug** builds, **symbols**, and IDE or debugger integration. CMake can generate everything debuggers need.

## Debug vs Release Builds

| Aspect | Debug | Release |
|--------|-------|---------|
| Optimization | Off (`-O0`) | High (`-O3`) |
| Debug symbols | Yes (`-g`) | Usually no |
| Macros like `NDEBUG` | Undefined | Defined (`assert` disabled) |
| Variable inspection | Reliable | Often optimized away |
| Performance | Slow | Fast |

Always debug with **Debug** or **RelWithDebInfo**:

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
```

CMake sets `CMAKE_CXX_FLAGS_DEBUG` per compiler:

```cmake
# Inspect defaults
cmake -B build -LAH | grep CXX_FLAGS_DEBUG
```

## Generate compile_commands.json (clangd / LSP)

```cmake
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
```

After configure:

```bash
cmake -B build
ln -sf build/compile_commands.json .   # optional: repo root for clangd
```

VS Code / Cursor **clangd** extension uses this for go-to-definition and errors.

## VS Code / Cursor Setup

**.vscode/extensions.json:**

```json
{
  "recommendations": ["ms-vscode.cpptools", "llvm-vs-code-extensions.vscode-clangd"]
}
```

**.vscode/settings.json:**

```json
{
  "cmake.configureOnOpen": true,
  "cmake.buildDirectory": "${workspaceFolder}/build",
  "cmake.generator": "Ninja",
  "C_Cpp.default.configurationProvider": "ms-vscode.cmake-tools",
  "clangd.arguments": ["--compile-commands-dir=${workspaceFolder}/build"]
}
```

Install **CMake Tools** extension — status bar: Configure, Build, Debug.

## launch.json for Debugging

**.vscode/launch.json:**

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug calc_app",
      "type": "cppdbg",
      "request": "launch",
      "program": "${workspaceFolder}/build/calc_app",
      "args": [],
      "cwd": "${workspaceFolder}",
      "preLaunchTask": "CMake: build",
      "MIMode": "lldb",
      "miDebuggerPath": "/usr/bin/lldb"
    }
  ]
}
```

| OS | `MIMode` | Typical debugger |
|----|----------|------------------|
| Linux | `gdb` | `/usr/bin/gdb` |
| macOS | `lldb` | `/usr/bin/lldb` |
| Windows | `cppvsdbg` or `gdb` | Visual Studio debugger / MinGW gdb |

On Windows with MSVC, use `"type": "cppvsdbg"` and CMake Tools' **debug** button — it auto-detects `calc_app.exe` under `build/Debug/`.

## CMake Tools Debug Integration

**CMakePresets.json** with debug preset:

```json
{
  "configurePresets": [
    {
      "name": "debug",
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/build",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Debug",
        "CMAKE_EXPORT_COMPILE_COMMANDS": "ON"
      }
    }
  ],
  "buildPresets": [
    { "name": "debug", "configurePreset": "debug" }
  ]
}
```

Workflow:

1. `CMake: Select Configure Preset` → `debug`
2. `CMake: Build`
3. Set breakpoint in editor
4. `CMake: Debug` (F5)

## Command-Line Debugging

### GDB (Linux)

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
gdb --args ./build/calc_app arg1 arg2

# Inside gdb:
# break calculator.cpp:12
# run
# next / step / print variable
# backtrace
```

### LLDB (macOS / Linux)

```bash
lldb ./build/calc_app
(lldb) breakpoint set --file calculator.cpp --line 12
(lldb) run
(lldb) frame variable
```

### MSVC (Windows)

```powershell
cmake -B build -G "Visual Studio 17 2022"
cmake --build build --config Debug
devenv build\CalcApp.sln   # open VS, F5 to debug
```

Or from Visual Studio: **File → Open → CMake** → select root `CMakeLists.txt`.

## Sanitizers (Catch Memory Bugs)

### AddressSanitizer (ASan)

```cmake
if(CMAKE_CXX_COMPILER_ID MATCHES "Clang|GNU")
    option(ENABLE_ASAN "Enable AddressSanitizer" OFF)
    if(ENABLE_ASAN)
        add_compile_options(-fsanitize=address -fno-omit-frame-pointer)
        add_link_options(-fsanitize=address)
    endif()
endif()
```

```bash
cmake -B build -DENABLE_ASAN=ON -DCMAKE_BUILD_TYPE=Debug
cmake --build build
./build/calc_app   # crashes with stack trace on use-after-free
```

### UndefinedBehaviorSanitizer (UBSan)

```cmake
add_compile_options(-fsanitize=undefined)
add_link_options(-fsanitize=undefined)
```

MSVC has **Address Sanitizer** in recent VS versions: `/fsanitize=address`.

## Debug Macros and Logging

```cmake
target_compile_definitions(calc PRIVATE
    $<$<CONFIG:Debug>:CALC_DEBUG=1>
)
```

```cpp
#if CALC_DEBUG
    std::cerr << "add(" << a << ", " << b << ")\n";
#endif
```

Prefer structured logging libraries in production; `CALC_DEBUG` is fine for learning.

## Debugging Tests with CTest

```bash
ctest --test-dir build --output-on-failure -V
```

Run single test:

```bash
ctest --test-dir build -R calculator --verbose
```

Debug test executable directly:

```bash
gdb --args ./build/tests/test_calculator
```

### GoogleTest Filter

```bash
./build/test_calculator_gtest --gtest_filter=Calculator.Add
```

## Common Debugging Scenarios

### Breakpoint Never Hits

- Built **Release** instead of Debug
- Wrong executable path in `launch.json`
- Optimized out code — build Debug `-O0`

### Symbols Missing

```cmake
# Ensure debug symbols on MSVC
target_compile_options(calc PRIVATE $<$<CONFIG:Debug>:/Zi>)
target_link_options(calc PRIVATE $<$<CONFIG:Debug>:/DEBUG>)
```

### DLL Not Found (Windows)

- Run from directory containing DLL
- Or copy DLLs post-build:

```cmake
add_custom_command(TARGET calc_app POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
        $<TARGET_FILE:other_dll_target>
        $<TARGET_FILE_DIR:calc_app>
)
```

### Source Path Mismatch

CMake uses absolute paths; if debugger shows wrong file, check `compile_commands.json` paths match workspace.

## Remote / Attach Debugging

Attach to running process:

```json
{
  "name": "Attach",
  "type": "cppdbg",
  "request": "attach",
  "processId": "${command:pickProcess}"
}
```

Docker: build Debug inside container with `-g`, run `gdbserver :2345 ./app`, connect from host IDE.

## Spark Engine in Practice

Spark is configured for IDE debugging out of the box:

```cmake
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
```

This generates `build/compile_commands.json` — symlink to repo root for **clangd** in VS Code/Cursor:

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
ln -sf build/compile_commands.json .
```

**Debug build:**

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
./build/SparkDemo
```

**Launch configuration** — point your debugger at `build/SparkDemo` (or `build/Debug/SparkDemo.exe` on MSVC multi-config).

**Shader build errors** — `add_custom_command` for SPIR-V shows up in verbose builds (`cmake --build build --verbose`); fix GLSL in `assets/shaders/`.

**Sanitizers** — add `-fsanitize=address` via `target_compile_options` for development builds to catch use-after-free in custom containers (`Array`, `UniquePtr`).

**GoogleTest** — enable with `-DSPARK_BUILD_TESTS=ON` and run `ctest --test-dir build` when tests are configured in `cmake/SparkTests.cmake`.

## Chapter Summary

- Debug with `CMAKE_BUILD_TYPE=Debug` and export `compile_commands.json`
- **CMake Tools** + **launch.json** integrate F5 debugging in VS Code/Cursor
- Use **gdb** / **lldb** / **Visual Studio** when preferring CLI or native IDE
- Enable **sanitizers** in CMake for heap and UB errors during development

**Next:** Continue to [OOP — Classes and Encapsulation](../2-oop/01-classes-and-encapsulation.md) or revisit [Building and Best Practices](../1-foundations/03-building-and-best-practices.md).
