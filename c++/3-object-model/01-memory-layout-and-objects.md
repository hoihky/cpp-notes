# Chapter: Memory Layout and Objects

Understanding **how C++ lays out objects in memory** explains performance, padding, inheritance, and why certain patterns (virtual functions, alignment) behave as they do.

## Storage Duration

| Duration | Examples | Lifetime |
|----------|----------|----------|
| **Automatic** | Local variables | Block scope |
| **Static** | `static int x`, global | Program lifetime |
| **Dynamic** | `new` / `malloc` | Until `delete` / `free` |
| **Thread-local** | `thread_local` | Per-thread |

```cpp
int global;              // static storage, zero-init
void f() {
    int local = 0;       // automatic — stack (usually)
    static int counter;  // static storage inside function
    auto* heap = new int{42};  // dynamic — free store
    delete heap;
}
```

## Object Representation

An object of type `T` occupies `sizeof(T)` bytes, possibly with **padding** for alignment.

```cpp
struct A {
    char c;   // 1 byte
    // 3 bytes padding
    int i;    // 4 bytes
};            // sizeof(A) == 8 (typical)

struct B {
    int i;
    char c;
};            // sizeof(B) == 8 — still padded to align int
```

**Alignment:** types must start at addresses divisible by `alignof(T)`. Reorder members (largest first) to reduce padding in hot structs.

## Stack vs Heap

```mermaid
flowchart TB
    subgraph Stack["Stack (per thread)"]
        Frames[Stack frames]
        Locals[Local variables]
    end
    subgraph Heap["Free store (heap)"]
        Dynamic[Objects from new / make_unique]
    end
    subgraph Static["Data segment"]
        Globals[Global / static variables]
    end
```

| Stack | Heap |
|-------|------|
| Fast allocation (pointer bump) | Slower; allocator bookkeeping |
| Limited size | Large (until OOM) |
| Automatic cleanup on scope exit | Manual or RAII |
| Cache-friendly for locals | Fragmentation possible |

## Class Object Layout

```cpp
class Widget {
    int id_;           // offset 0
    double value_;     // offset 8 (after padding)
    bool active_;      // offset 16
};
```

Non-static data members appear in **declaration order**. Empty base optimization (EBO) can make empty base subobjects take zero size in derived classes.

## Inheritance Layout

**Single inheritance** — base subobject at start of derived:

```cpp
class Base { int b_; };
class Derived : public Base { int d_; };
// Layout: [ Base::b_ | Derived::d_ ]
```

**Multiple inheritance** — multiple base subobjects at different offsets:

```cpp
class A { int a_; };
class B { int b_; };
class C : public A, public B { int c_; };
// [ A | B | C data ] — &C may differ from &static_cast<A*>(c)
```

## Virtual Functions and Extra Data

A class with **virtual functions** typically has a hidden **vtable pointer** (`vptr`) per object:

```cpp
class Poly {
    virtual void foo();
    int x_;
};
// Typical layout: [ vptr | x_ | ... ]
```

`sizeof(Poly)` includes `vptr` even on first virtual function. No vptr if no virtual functions.

## Standard Layout and Trivial Types

| Trait | Meaning |
|-------|---------|
| **Trivial** | Copy = `memcpy`; no user destructor |
| **Standard-layout** | C-compatible layout; single inheritance chain |
| **POD** (deprecated term) | Trivial + standard-layout |

```cpp
static_assert(std::is_trivially_copyable_v<int>);
static_assert(std::is_standard_layout_v<int>);
```

Useful for binary I/O and interop with C — but prefer explicit serialization over raw `memcpy` of structs with padding.

## `alignas` and `alignof`

```cpp
alignas(64) struct CacheLine {
    int counter;
};  // align to cache line — avoid false sharing in concurrency

constexpr std::size_t a = alignof(double);  // often 8
```

## Placement New

Construct object at **existing** memory:

```cpp
alignas(std::string) std::byte buffer[sizeof(std::string)];
std::string* s = new (buffer) std::string{"hello"};
s->~string();  // must destroy manually — no delete
```

Used in allocators, embedded systems, and `std::optional`-style storage.

## Spark Engine in Practice

Spark's custom containers make memory layout visible in source you can read.

**`LinkedListNode<T>`** — explicit three-pointer node layout:

```cpp
// spark/include/spark/core/LinkedList.hpp
template<typename T>
struct LinkedListNode {
    T value;
    LinkedListNode* prev = nullptr;
    LinkedListNode* next = nullptr;
};
```

**`SharedControlBlock<T>`** — separate heap block holding refcounts and object pointer (mirrors `std::shared_ptr`):

```cpp
// spark/include/spark/memory/SharedPtr.hpp
struct SharedControlBlock {
    std::size_t strongCount = 0;
    std::size_t weakCount = 0;
    T* object = nullptr;
};
```

The `SharedPtr` object itself is just a pointer to this control block — two `sizeof(void*)` parts on the stack.

**`Array<T>`** — contiguous `T* data` with `count` and `capacity`; elements constructed via placement `new` into raw storage from `::operator new`.

**`GameComponent` hierarchy** — each polymorphic component carries a hidden **vptr** (typically 8 bytes on 64-bit) before its data members. `MeshComponent` adds mesh pointer + material refs after the vtable pointer.

**`enum class ComponentKind : std::uint32_t`** — fixed underlying type, no padding surprises when stored in arrays or serialized.

Reading `sizeof` implications in Spark helps connect abstract object-model rules to real engine structs.

## Chapter Summary

- Objects have **size**, **alignment**, and optional **padding**
- **Stack** for locals; **heap** for dynamic lifetime; **static** for globals
- **Inheritance** composes subobjects; **virtual** adds vptr
- Use `alignof` / `alignas` when alignment matters

**Next:** [Vtables and Dynamic Dispatch](02-vtables-and-dynamic-dispatch.md)
