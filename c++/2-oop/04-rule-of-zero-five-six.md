# Chapter 7: Rule of Zero, Five, and Six

C++ objects that manage resources must define **special member functions** correctly. Modern style prefers **Rule of Zero** — let the compiler generate them by composing standard types.

## The Special Members

| Function | Purpose |
|----------|---------|
| Default constructor | `T()` |
| Destructor | `~T()` — cleanup |
| Copy constructor | `T(const T&)` |
| Copy assignment | `operator=(const T&)` |
| Move constructor (C++11) | `T(T&&)` |
| Move assignment (C++11) | `operator=(T&&)` |

C++11: **Rule of Five** — if you define one, consider all five (plus destructor).

C++20 adds **comparison operators** → **Rule of Six** with spaceship.

## Rule of Zero

If your class members already manage resources, **do not** write special members:

```cpp
class Employee {
    std::string name_;
    std::vector<int> project_ids_;
    std::unique_ptr<PayrollInfo> payroll_;
public:
    Employee(std::string name, std::vector<int> ids)
        : name_{std::move(name)}
        , project_ids_{std::move(ids)}
        , payroll_{std::make_unique<PayrollInfo>()}
    {}

    // Compiler-generated copy/move/destructor are correct
};
```

`std::string`, `std::vector`, `std::unique_ptr` already handle copying/moving/destruction.

## When You Need Custom Members

Replace raw pointers with standard containers when possible. If you must own raw memory:

```cpp
class Buffer {
    std::size_t size_;
    char* data_;
public:
    explicit Buffer(std::size_t n)
        : size_{n}, data_{new char[n]} {}

    ~Buffer() { delete[] data_; }

    Buffer(const Buffer& other)
        : size_{other.size_}, data_{new char[other.size_]} {
        std::copy_n(other.data_, size_, data_);
    }

    Buffer& operator=(const Buffer& other) {
        if (this != &other) {
            Buffer tmp{other};
            swap(tmp);
        }
        return *this;
    }

    Buffer(Buffer&& other) noexcept
        : size_{other.size_}, data_{other.data_} {
        other.data_ = nullptr;
        other.size_ = 0;
    }

    Buffer& operator=(Buffer&& other) noexcept {
        swap(other);
        return *this;
    }

    void swap(Buffer& other) noexcept {
        using std::swap;
        swap(size_, other.size_);
        swap(data_, other.data_);
    }
};
```

**Better:** `std::vector<char> data_;` → Rule of Zero.

## Copy-and-Swap Idiom

```cpp
Widget& operator=(Widget other) {
    swap(other);
    return *this;
}
```

## `= default` and `= delete`

```cpp
class UniqueHandle {
    int fd_{-1};
public:
    UniqueHandle(const UniqueHandle&) = delete;
    UniqueHandle& operator=(const UniqueHandle&) = delete;
    UniqueHandle(UniqueHandle&& other) noexcept : fd_{other.fd_} {
        other.fd_ = -1;
    }
    ~UniqueHandle() { if (fd_ >= 0) ::close(fd_); }
};
```

## Rule of Six (C++20)

```cpp
class Version {
    int major_, minor_;
public:
    auto operator<=>(const Version&) const = default;
    bool operator==(const Version&) const = default;
};
```

## Spark Engine in Practice

Spark applies the Rule of Five deliberately — different types need different special-member policies:

| Type | Policy | Reason |
|------|--------|--------|
| `GameObject` | All five **deleted** | Entity identity is immovable; lives at a fixed `GameWorld` index |
| `GameComponent` | Copy **deleted**, destructor **default** | Components are non-copyable; polymorphic teardown via virtual dtor |
| `UniquePtr<T>` | Copy **deleted**, move **defined** | Exclusive ownership |
| `Array<T>` | Rule of Five **implemented** | Owns raw storage with placement-new |
| `Engine` | Copy/move **deleted** | Single owner of subsystems via pimpl |

`GameObject` is the clearest example of "delete what must not happen":

```cpp
GameObject(const GameObject&) = delete;
GameObject& operator=(const GameObject&) = delete;
GameObject(GameObject&&) = delete;
GameObject& operator=(GameObject&&) = delete;
```

If entities could be moved, pointers held by scripts, physics, and the scene graph would dangle. Deleting move forces all code to work with stable `GameObject*` handles.

`Array<T>` follows the full Rule of Five because it manages uninitialized storage:

```cpp
Array(Array&& other) noexcept : data(other.data), count(other.count), capacity(other.capacity) {
    other.data = nullptr;
    other.count = 0;
    other.capacity = 0;
}
```

This is the same pointer-theft pattern as `std::vector`'s move constructor — a textbook Rule-of-Five implementation you can read without template noise from the standard library.

## Chapter Summary

- **Rule of Zero** — use RAII members; let compiler generate specials
- **Rule of Five/Six** — custom resource → define or delete all specials
- Prefer `vector`, smart pointers over manual `new`/`delete`

**Next:** [Introduction to CMake](../11-cmake/01-introduction-to-cmake.md) (recommended before advanced topics), then [Memory Layout](../3-object-model/01-memory-layout-and-objects.md) when available.
