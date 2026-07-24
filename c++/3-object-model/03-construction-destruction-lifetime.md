---
title: Construction, Destruction, and Lifetime
order: 3
---

# Chapter: Construction, Destruction, and Lifetime

C++ guarantees a precise **order** for constructing and destroying objects. Violating lifetime rules causes undefined behavior.

## Construction Order

### Members

Initialized in **declaration order**, not initializer-list order:

```cpp
class Bad {
    int a_;
    int b_;
public:
    Bad(int x) : b_{x}, a_{b_} {}  // UB: a_ uses uninitialized b_
};
```

### Bases and Members

```cpp
class Base { public: Base() { std::println("Base"); } };
class Member { public: Member() { std::println("Member"); } };
class Derived : public Base {
    Member m_;
public:
    Derived() { std::println("Derived"); }
};
// Output: Base → Member → Derived
```

### Destruction Order

**Reverse** of construction: Derived → Member → Base.

## Three-Phase Construction

1. **Allocate** storage (stack, static, or `operator new`)
2. **Construct** each subobject (bases, then members)
3. **Run** constructor body

If construction throws, already-constructed subobjects are **destroyed** automatically.

## Delegating and Inheriting Constructors

```cpp
class Widget {
    int a_, b_;
public:
    Widget(int a, int b) : a_{a}, b_{b} {}
    Widget() : Widget(0, 0) {}  // delegating (C++11)
};

class Derived : public Widget {
public:
    using Widget::Widget;  // inheriting constructors (C++11)
};
```

## Copy Elision and NRVO

```cpp
Widget make() {
    Widget w;
    return w;  // NRVO — may construct directly in caller's storage
}

Widget x = make();  // Often zero copies (C++17 guaranteed in many cases)
```

**Mandatory copy elision (C++17):** `Widget x = Widget(Widget(make()));` — no move/copy even if move is deleted.

## Lifetime Extension

```cpp
const std::string& r = std::string{"temp"};  // BAD — dangling after full-expression

std::string s = "ok";
const std::string& ref = s;  // OK — lifetime of s

const std::string& extended = []() -> const std::string& {
    static std::string cache;
    return cache;
}();
```

Temporary bound to `const&` extends lifetime to reference's scope.

## `std::optional` and Manual Lifetime

```cpp
std::optional<BigObject> opt;
opt.emplace(arg1, arg2);  // construct in place
opt.reset();              // destroy
```

Placement new + explicit destructor for advanced cases.

## `union` and Active Member

Only one union member is **active** at a time (C++11+ restricted further with non-trivial types). `std::variant` is the type-safe alternative.

## Static and Thread-Local Initialization

```cpp
const std::string& get_config() {
    static std::string config = load_from_disk();  // thread-safe once (C++11)
    return config;
}
```

**Static initialization order fiasco** — avoid cross-TU static dependencies; use function-local statics.

## Destroying Polymorphic Objects

```cpp
std::unique_ptr<Base> p = std::make_unique<Derived>();
// unique_ptr calls ~Derived via virtual ~Base
```

Never `delete` through base pointer without virtual destructor.

## Chapter Summary

- Construct: **bases → members → body**; destroy **reverse**
- Member init order = **declaration** order
- NRVO/copy elision avoids redundant moves
- Respect **object lifetime** — no dangling references

**Next:** [Casting and RTTI](04-casting-and-rtti.html)
