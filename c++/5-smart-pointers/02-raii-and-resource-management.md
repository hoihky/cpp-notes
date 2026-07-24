---
title: RAII and Resource Management
order: 2
---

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

## Chapter Summary

- **RAII** — acquire in ctor, release in dtor
- Stack unwinding destroys locals — no leaks on exceptions
- Smart pointers and standard locks are RAII wrappers
- Prefer scoped objects over manual cleanup

**Next:** [Containers Overview](../std-library/01-containers-overview.html)
