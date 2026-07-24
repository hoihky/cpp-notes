---
title: Casting and RTTI
order: 4
---

# Chapter: Casting and RTTI

C++ provides **four named casts** and **RTTI** (Run-Time Type Information) for safe-ish downcasting and type queries. Prefer alternatives when possible.

## The Four Casts

| Cast | Purpose |
|------|---------|
| `static_cast` | Related types, numeric conversion, `void*` |
| `const_cast` | Add/remove `const`/`volatile` (rare, legacy interop) |
| `reinterpret_cast` | Low-level bit reinterpretation — dangerous |
| `dynamic_cast` | Polymorphic downcast / cross-cast — runtime check |

### `static_cast`

```cpp
double d = 3.14;
int i = static_cast<int>(d);

Derived* pd = static_cast<Derived*>(pBase);  // no runtime check — UB if wrong
```

Use for well-defined conversions the compiler cannot infer.

### `dynamic_cast`

```cpp
Base* p = /* ... */;
if (auto* d = dynamic_cast<Derived*>(p)) {
    d->derived_only();
}

try {
    auto& d = dynamic_cast<Derived&>(*p);
} catch (const std::bad_cast&) {
    // reference form throws on failure
}
```

Requires **polymorphic** base (virtual function). Returns `nullptr` for pointers on failure.

### `const_cast`

```cpp
void legacy_api(char* s);
void wrapper(const std::string& s) {
    legacy_api(const_cast<char*>(s.c_str()));  // only if API does not modify
}
```

Do not use to violate `const` on objects that are actually const.

### `reinterpret_cast`

```cpp
std::uintptr_t addr = reinterpret_cast<std::uintptr_t>(ptr);
```

Implementation-defined; avoid in portable code except low-level systems.

## Prefer C++ Style

```cpp
// Avoid C-style
int x = (int)3.14;

// Use
int x = static_cast<int>(3.14);
```

## `typeid` and `type_info`

```cpp
#include <typeinfo>

const std::type_info& t1 = typeid(42);
const std::type_info& t2 = typeid(*polymorphic_ptr);

if (t2 == typeid(Derived)) { /* ... */ }
std::cout << t2.name();  // implementation-defined mangled name
```

For polymorphic lvalues, `typeid` uses **dynamic type**; otherwise static type.

## `std::any` (C++17) — Type Erasure

```cpp
std::any a = 42;
a = std::string{"hello"};

if (a.type() == typeid(std::string)) {
    auto& s = std::any_cast<std::string&>(a);
}
```

Runtime type storage without inheritance hierarchy.

## Avoiding RTTI

| Technique | When |
|-----------|------|
| Virtual functions | Behavior varies by type |
| `std::variant` + `visit` | Closed set of types |
| `std::optional` / templates | Compile-time dispatch |
| Type tags / enums | Manual discriminator |

RTTI adds binary size and virtual table metadata — some embedded builds disable it (`-fno-rtti`).

## Chapter Summary

- Use **`static_cast`** for known-safe conversions
- Use **`dynamic_cast`** for polymorphic downcasts when needed
- Avoid **`reinterpret_cast`** unless you are implementing allocators/drivers
- **`typeid`** / **`std::any`** for runtime type queries; prefer `variant` when possible

**Next:** [Value Categories](move-semantics/01-value-categories.html)
