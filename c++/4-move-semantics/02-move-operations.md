# Chapter: Move Operations

**Move constructor** and **move assignment** transfer resources from a source object instead of copying — critical for `vector`, `string`, and unique ownership types.

## Move Constructor

```cpp
class Buffer {
    std::size_t size_;
    char* data_;
public:
    Buffer(Buffer&& other) noexcept
        : size_{other.size_}
        , data_{other.data_}
    {
        other.data_ = nullptr;
        other.size_ = 0;
    }
};
```

**Pilfer** other's pointer; leave other in valid empty state.

## Move Assignment

```cpp
Buffer& operator=(Buffer&& other) noexcept {
    if (this != &other) {
        delete[] data_;
        data_ = other.data_;
        size_ = other.size_;
        other.data_ = nullptr;
        other.size_ = 0;
    }
    return *this;
}
```

Or **move-and-swap** for strong exception safety.

## `noexcept` on Moves

```cpp
std::vector<Widget> v;
v.push_back(Widget{});  // may reallocate
```

If `Widget` move is **not** `noexcept`, `vector` may **copy** on reallocation (C++11 guarantee). Mark moves `noexcept` when they cannot throw (raw pointer swaps).

## Compiler-Generated Moves

If you don't declare them, compiler generates **move** when copy/destructor don't interfere:

```cpp
struct Point { int x, y; };
Point a{1, 2};
Point b = std::move(a);  // trivial move — copies bits
```

Declaring **destructor** or **copy** operations can **suppress** implicit move (Rule of Five).

## `std::vector` Move

```cpp
std::vector<int> big(1'000'000);
std::vector<int> moved = std::move(big);
// big.size() may be 0; moved owns buffer — O(1) not O(n)
```

## Returning Locals

```cpp
std::vector<int> make() {
    std::vector<int> v{1, 2, 3};
    return v;  // move or NRVO — never copy in practice
}
```

Don't `std::move` local return — can **block** NRVO.

## Moved-From State

Standard library types are **valid but unspecified** after move:

```cpp
std::string s1 = "hello";
std::string s2 = std::move(s1);
// s1 may be ""; may be "hello"; must be assignable/destructible
s1.clear();  // OK
```

## When Copies Still Happen

- lvalue passed where move expected — use `std::move` explicitly
- `const T` — no move (falls back to copy)
- Container growth without `noexcept` move

## Implementing Move for RAII Class

```cpp
class File {
    int fd_{-1};
public:
    File(File&& o) noexcept : fd_{o.fd_} { o.fd_ = -1; }
    File& operator=(File&& o) noexcept {
        File tmp{std::move(o)};
        swap(tmp);
        return *this;
    }
    ~File() { if (fd_ >= 0) ::close(fd_); }
};
```

Better: wrap in `std::unique_ptr` with custom deleter → Rule of Zero.

## Afire Engine in Practice

Afire's `Array<T>` move constructor **steals** the three-tuple `(data, count, capacity)` in O(1):

```cpp
Array(Array&& other) noexcept
    : data(other.data), count(other.count), capacity(other.capacity) {
    other.data = nullptr;
    other.count = 0;
    other.capacity = 0;
}
```

The moved-from `Array` is empty but valid — exactly the moved-from state requirement from this chapter.

`UniquePtr`'s move constructor nulls the source pointer:

```cpp
constexpr UniquePtr(UniquePtr&& other) noexcept : ptr(other.ptr) {
    other.ptr = nullptr;
}
```

`Utf8String` uses `= default` on its move operations because its only member is an `Array<char>` that already moves correctly — Rule of Zero through composition.

In demo code, `Connect3Demo::MakeGemAtlas()` builds a pixel buffer, then chains moves into a texture and finally into a `SharedPtr` — no copies of large buffers:

```cpp
auto pixels = GenerateGemPixels(width, height);
auto texture = MakeShared<Texture2D>(MoveTemp(pixels), width, height);
```

`ReleaseRootElement() { return MoveTemp(root); }` on editor panels transfers `UniquePtr<IUiElement>` ownership to the caller — move as return value avoids copying an entire UI subtree.

## Chapter Summary

- **Move** transfers ownership in O(1) for heap buffers
- Mark moves **`noexcept`** for standard container optimization
- **`std::move`** casts to rvalue; doesn't move by itself
- Moved-from objects must remain **destructible/assignable**

**Next:** [Perfect Forwarding](03-perfect-forwarding.md)
