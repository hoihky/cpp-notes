# Chapter: Value Categories

**Move semantics** (C++11) rests on **value categories**: whether an expression refers to an object you can read from, move from, or both.

## The Five Categories (C++11)

```mermaid
flowchart TB
    subgraph glvalue["glvalue"]
        lvalue[lvalue]
        xvalue[xvalue]
    end
    subgraph rvalue["rvalue"]
        xvalue
        prvalue[prvalue]
    end
    glvalue --> readable[Has identity — location]
    rvalue --> movable[Can be moved from]
```

| Category | Has identity? | Can move from? | Examples |
|----------|---------------|----------------|----------|
| **lvalue** | Yes | No | `x`, `*p`, `arr[0]` |
| **xvalue** | Yes | Yes | `std::move(x)`, return by `T&&` |
| **prvalue** | No | Yes | `42`, `std::string{"hi"}`, `f()` return by value |
| **glvalue** | Yes | — | lvalue or xvalue |
| **rvalue** | — | Yes | xvalue or prvalue |

## lvalues

Named objects, references you can assign to:

```cpp
int x = 10;
int& ref = x;       // lvalue reference
const int& cref = x;
```

## rvalues

Temporaries and things about to be destroyed:

```cpp
int y = x + 5;                    // prvalue x+5
std::string s = std::string{"a"}; // prvalue temporary (may be elided)
```

## xvalues — "Expiring" lvalues

```cpp
std::vector<int> v{1, 2, 3};
std::vector<int> w = std::move(v);  // std::move(v) is xvalue
// v is valid but unspecified state — don't use except assign/destroy
```

`std::move` does **not** move anything — it **casts** to rvalue reference.

## References

```cpp
int x = 0;
int& lr = x;           // lvalue reference — bind to lvalue
const int& clr = 42;   // const lvalue ref binds to prvalue (extends lifetime)

int&& rr = 5;          // rvalue reference — bind to rvalue only
// int&& bad = x;      // error
int&& ok = std::move(x);
```

## Parameter Binding

```cpp
void by_value(std::string s);              // copy or move from argument
void by_const_ref(const std::string& s);   // bind to lvalue or rvalue — no copy
void by_rref(std::string&& s);             // only rvalues
```

| Argument | `const T&` | `T&&` |
|----------|------------|-------|
| lvalue | binds | error |
| rvalue | binds | binds (move) |

## Why This Matters

Move constructors take `T&&` — only invoked for rvalues. lvalues use copy unless you `std::move`.

```cpp
std::vector<int> a{1, 2, 3};
std::vector<int> b = a;             // copy
std::vector<int> c = std::move(a);  // move
```

## `decltype` and Value Category

```cpp
int x = 0;
decltype(x) a = x;      // int
decltype((x)) b = x;  // int& — (x) is lvalue
```

## Afire Engine in Practice

Afire's `MoveTemp` and `Forward` utilities make value categories explicit in engine code:

```cpp
// afire/include/afire/core/Utility.hpp
template<typename T>
constexpr typename RemoveReference<T>::Type&& MoveTemp(T&& value) noexcept {
    return static_cast<typename RemoveReference<T>::Type&&>(value);
}
```

When `T` is deduced as `Utf8String&` (lvalue), `MoveTemp` produces an xvalue — enabling move construction. When `T` is `Utf8String&&` (already an rvalue), it forwards unchanged.

`Array::PushBack` provides two overloads — one for lvalues (copy), one for rvalues (move):

```cpp
void PushBack(const T& value);  // lvalue → copy
void PushBack(T&& value);       // rvalue → MoveTemp inside
```

`UniquePtr` is move-only: assigning or returning transfers the rvalue reference; copying an lvalue `UniquePtr` is a compile error because the copy constructor is deleted.

Reading Afire's ownership code trains you to ask "is this an lvalue or rvalue?" at every transfer point — the same discipline required for correct `std::move` usage.

## Chapter Summary

- **lvalue** — named, persistent; **prvalue** — pure temporary
- **xvalue** — expiring (e.g. `std::move` result)
- **rvalue references** (`T&&`) enable move; `std::move` is a cast
- Pass `const T&` for read-only; `T&&` + move for sink parameters

**Next:** [Move Operations](02-move-operations.md)
