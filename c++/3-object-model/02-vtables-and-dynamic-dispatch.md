# Chapter: Vtables and Dynamic Dispatch

**Runtime polymorphism** in C++ is implemented via **virtual tables (vtables)** and **virtual pointers (vptrs)**. This chapter explains the mechanism behind `virtual` calls.

## How a Virtual Call Works

```cpp
class Animal {
public:
    virtual void speak() const { std::println("..."); }
    virtual ~Animal() = default;
};

class Dog : public Animal {
public:
    void speak() const override { std::println("woof"); }
};

void listen(const Animal& a) {
    a.speak();  // dynamic dispatch
}
```

```mermaid
sequenceDiagram
    participant Code as listen()
    participant Obj as Dog object
    participant VTable as Dog vtable
    participant Fn as Dog::speak

    Code->>Obj: read vptr
    Obj->>VTable: lookup speak slot
    VTable->>Fn: call
```

1. Object's **vptr** points to class's **vtable**
2. Vtable holds pointers to **overridden** virtual functions
3. Call indexes vtable (e.g., slot for `speak`) and jumps indirectly

## Vtable Structure (Conceptual)

```
Dog object:     [ vptr ] [ Animal subobject data ] [ Dog data ]
                    |
                    v
Dog vtable:     [ &typeinfo ] [ &Dog::speak ] [ &Dog::~Dog ] ...
```

- **One vtable per class** with virtual functions (shared by all instances)
- **One vptr per object** (stored in object memory)
- **Non-virtual** calls compile to direct function address — no vtable

## Cost of Virtual Functions

| Cost | Notes |
|------|-------|
| Memory | vptr per object + vtable per class |
| Indirect call | Harder to inline; branch prediction |
| Cache | Extra pointer chase |

For hot inner loops, prefer **static dispatch** (`template`, `std::variant` + `visit`) when types are known at compile time.

## Virtual Destructor

```cpp
class Base {
public:
    virtual ~Base() = default;
};

class Derived : public Base {
    std::vector<int> data_;
};

std::unique_ptr<Base> p = std::make_unique<Derived>();
// ~unique_ptr calls ~Base() virtually → ~Derived() → destroys vector
```

Without `virtual ~Base()`, deleting through `Base*` runs only `~Base()` — **undefined behavior** for derived members.

## Pure Virtual and Abstract Classes

```cpp
class IShape {
public:
    virtual double area() const = 0;  // no vtable entry for default — must override
    virtual ~IShape() = default;
};
```

Abstract class still has vtable; pure virtual functions may use **vtable stub** that calls `abort` if invoked incorrectly.

## `final` and Devirtualization

```cpp
class Fast final : public Base {
    void compute() override final;
};
```

Compiler may **devirtualize** calls on `Fast` or `final` types when it proves dynamic type.

## Multiple Inheritance and Vtables

Each base with virtual functions may have its own **vptr** in the derived object:

```cpp
class A { virtual void fa(); };
class B { virtual void fb(); };
class C : public A, public B { };
```

Casting `C*` to `A*` vs `B*` may adjust pointer offset. `dynamic_cast` uses **type info** to compute correct addresses.

## RTTI and `typeid`

Each polymorphic class links **type_info** in vtable for `typeid` and `dynamic_cast`. See next chapters for RTTI details.

## When Not to Use Virtual

- Performance-critical tight loops
- **CRTP** static polymorphism:

```cpp
template<typename Derived>
class CuriouslyRecurring {
public:
    void interface() {
        static_cast<Derived*>(this)->implementation();
    }
};
```

- **std::variant** for closed type sets

## Afire Engine in Practice

Every `GameComponent` subclass carries a **vtable pointer** (vptr). When `GameObject::UpdateComponents` calls `c->OnUpdate(...)`, the CPU loads the vptr, indexes into the vtable, and jumps indirectly — exactly the mechanism described above.

`GameComponent` declares six virtual functions (`Kind`, `OnAttach`, `OnDetach`, `OnUpdate`, `OnSignal`, `UpdatePriority`). Concrete components override only what they need; defaults in the base handle the rest.

`ComponentSnapshotRegistry` dispatches serialization through `IComponentSnapshotHandler` — another vtable:

```cpp
class IComponentSnapshotHandler {
public:
    virtual ~IComponentSnapshotHandler() = default;
    virtual bool TryCapture(const GameComponent& component, /* ... */) = 0;
    virtual bool TryRestore(GameObject& object, /* ... */) = 0;
};
```

Each handler (`TransformSnapshotHandler`, `MeshSnapshotHandler`, …) is a `final` class registered at startup. The registry stores `UniquePtr<IComponentSnapshotHandler>` and calls `TryCapture` through the base pointer — runtime plugin-style extensibility without recompiling the serializer.

Compare this to `GetComponent<T>()`, which uses `static_cast` after a `Kind()` enum check — **no vtable** on the query path, only on the lifecycle hooks. Afire chooses virtual dispatch where behavior varies at runtime, and compile-time dispatch where the type is known.

## Chapter Summary

- **vptr** per object → **vtable** per class → indirect call
- Virtual destructor required for polymorphic deletion
- Virtual calls have runtime cost; use templates/variant when types are fixed

**Next:** [Construction, Destruction, and Lifetime](03-construction-destruction-lifetime.md)
