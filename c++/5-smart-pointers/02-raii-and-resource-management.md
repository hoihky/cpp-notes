# Chapter: RAII and Resource Management

**RAII** (Resource Acquisition Is Initialization) binds resource lifetime to object lifetime — the central idiom of modern C++.

## The RAII Pattern

```cpp
class LockGuard {
    std::mutex& m_;
public:
    explicit LockGuard(std::mutex& m) : m_{m} { m_.lock(); }
    ~LockGuard() { m_.unlock(); }
    LockGuard(const LockGuard&) = delete;
};

void critical(std::mutex& m) {
    LockGuard g{m};
    // ... protected work — unlock even if exception
}
```

Acquire in **constructor**, release in **destructor**.

## Standard RAII Types

| Resource | RAII wrapper |
|----------|--------------|
| Heap memory | `unique_ptr`, `vector`, `string` |
| File | `std::fstream`, `unique_ptr<FILE, Deleter>` |
| Mutex | `std::lock_guard`, `std::unique_lock` |
| Socket | custom class or library wrapper |
| Scope exit action | C++11: custom; C++23: `std::scope_exit` |

```cpp
std::lock_guard lock{mutex};
std::fstream file{"data.txt"};
auto db = std::make_unique<Connection>(url);
```

## Exception Safety Guarantees

| Guarantee | Meaning |
|-----------|---------|
| **No-throw** | Never fails |
| **Strong** | Failure leaves state unchanged |
| **Basic** | Invariants hold; no leaks |
| **None** | UB possible |

RAII + destructors provide **basic** guarantee automatically on stack unwind.

## `unique_ptr` as RAII

```cpp
void process() {
    auto buffer = std::make_unique<std::byte[]>(4096);
    parse(buffer.get());
    // delete[] automatic
}
```

## Scope Guards (Manual)

```cpp
auto cleanup = [&] { fclose(f); };
struct ScopeExit {
    std::function<void()> f;
    ~ScopeExit() { if (f) f(); }
} guard{cleanup};
```

## Don't Mix RAII and Manual Release

```cpp
// BAD
auto p = std::make_unique<int>(5);
release_to_c_api(p.release());  // who owns now?

// GOOD — custom deleter calls C API
using CHandle = std::unique_ptr<Handle, void(*)(Handle*)>;
```

## Garbage Collection vs RAII

| GC languages | C++ RAII |
|--------------|----------|
| Collect later | Deterministic destruction |
| Memory only | Any resource (file, lock, handle) |
| Runtime cost | Zero overhead when scoped |

## `finally` Equivalent

C++ has no `finally` — destructor **is** finally for scoped objects.

```cpp
void f() {
    Resource r;
    try {
        risky();
    } catch (...) {
        // r.~Resource() still runs when f exits
        throw;
    }
}
```

## Spark Engine in Practice

RAII is the organizing principle of Spark's resource management:

**Pimpl** — `Engine` owns `UniquePtr<Impl>`. When `Engine` is destroyed, `~Impl` shuts down GLFW, Vulkan, audio, and input in the correct order without exposing any of those types in the public header.

**Exclusive ownership** — `GameWorld` stores `Array<UniquePtr<GameObject>>`. When the world is destroyed, every entity and its components are cleaned up automatically.

**Shared GPU assets** — `SharedPtr<Mesh>` and `SharedPtr<Texture2D>` live in asset caches. When the last drawable releases a mesh, the destructor runs and GPU buffers are freed.

**Thread lifecycle** — `GameWorldAssetLoader::Shutdown()` is explicit RAII-by-convention:

```cpp
void GameWorldAssetLoader::Shutdown() {
    {
        std::lock_guard<std::mutex> lock(mutex);
        stop.store(true);
    }
    cv.notify_all();
    if (worker.joinable()) {
        worker.join();  // wait for worker to finish current job
    }
    // clear queues under lock
}
```

The destructor calls `Shutdown()` if the user forgot — defense in depth. Compare to Vulkan capture helpers (`VulkanVideoCapture::Destroy()`) that release GPU resources deterministically before the device is destroyed.

Every `UniquePtr::Reset()` and `SharedPtr` refcount reaching zero triggers the correct destructor — no manual `delete` scattered through gameplay code.

## Chapter Summary

- **RAII** — acquire in ctor, release in dtor
- Stack unwinding destroys locals — no leaks on exceptions
- Smart pointers and standard locks are RAII wrappers
- Prefer scoped objects over manual cleanup

**Next:** [Containers Overview](../7-std-library/01-containers-overview.md)
