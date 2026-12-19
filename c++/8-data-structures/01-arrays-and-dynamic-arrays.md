# Chapter: Arrays and Dynamic Arrays

**Arrays** store elements in contiguous memory — cache-friendly, indexable in O(1).

## Static Array

```cpp
int arr[5] = {1, 2, 3, 4, 5};
std::array<int, 5> sa{1, 2, 3, 4, 5};

static_assert(sa.size() == 5);
sa[0] = 10;
```

`std::array` — size in type, iterators, no decay to pointer.

## Dynamic Array Implementation

```cpp
template<typename T>
class DynamicArray {
    T* data_{nullptr};
    std::size_t size_{0};
    std::size_t capacity_{0};

    void reallocate(std::size_t new_cap) {
        T* new_data = static_cast<T*>(::operator new(new_cap * sizeof(T)));
        for (std::size_t i = 0; i < size_; ++i)
            new (new_data + i) T(std::move(data_[i]));
        clear_and_deallocate();
        data_ = new_data;
        capacity_ = new_cap;
    }

    void clear_and_deallocate() {
        for (std::size_t i = 0; i < size_; ++i)
            data_[i].~T();
        ::operator delete(data_);
        data_ = nullptr;
        size_ = capacity_ = 0;
    }

public:
    ~DynamicArray() { clear_and_deallocate(); }

    void push_back(const T& value) {
        if (size_ == capacity_)
            reallocate(capacity_ == 0 ? 4 : capacity_ * 2);
        new (data_ + size_) T(value);
        ++size_;
    }

    void push_back(T&& value) {
        if (size_ == capacity_)
            reallocate(capacity_ == 0 ? 4 : capacity_ * 2);
        new (data_ + size_) T(std::move(value));
        ++size_;
    }

    T& operator[](std::size_t i) { return data_[i]; }
    std::size_t size() const { return size_; }
};
```

**Growth factor** 2× — amortized O(1) `push_back`.

## `std::vector` Internals (Typical)

| Field | Purpose |
|-------|---------|
| `begin` | Pointer to storage |
| `size` | Element count |
| `capacity` | Allocated slots |

Move: steal pointer — O(1). Copy: duplicate all elements — O(n).

## Insertion and Deletion

| Operation | Array |
|-----------|-------|
| Access `i` | O(1) |
| Push back | O(1) amortized |
| Insert middle | O(n) — shift elements |
| Erase middle | O(n) |

## Iterator Invalidation

Reallocation invalidates all iterators; erase invalidates from erase point onward.

## Use `std::vector` in Production

Custom dynamic arrays teach allocation; **`std::vector`** adds exception safety, allocators, debug checks.

## Afire Engine in Practice

Afire implements `Array<T>` — a `std::vector`-like dynamic array used throughout the engine instead of pulling in the full STL container for every subsystem.

Key design points visible in the source:

```cpp
// afire/include/afire/core/Array.hpp
template<typename T>
class Array {
    T* data = nullptr;
    std::size_t count = 0;
    std::size_t capacity = 0;
public:
    void PushBack(const T& value);
    void PushBack(T&& value);
    void Reserve(std::size_t newCapacity);
    // Rule of Five: copy, move, destructor
};
```

**Geometric growth** — `Reserve` doubles capacity when full, giving amortized O(1) `PushBack` — same strategy as `std::vector`.

**Placement new** — elements are constructed in uninitialized storage:

```cpp
new (data + count) T(MoveTemp(value));
++count;
```

**Contiguous iteration** — `GameWorld` stores `Array<UniquePtr<GameObject>>`; the update loop walks raw pointers with index access, maximizing cache locality.

`GameObject::children` is `Array<GameObject*>` — non-owning pointers to child entities in the scene hierarchy. Ownership stays with `GameWorld`; the array is just a view of relationships.

Reading `Array.hpp` side-by-side with the `std::vector` chapter makes the standard library's design choices concrete rather than magical.

## Chapter Summary

- **Contiguous** storage — O(1) index, great cache locality
- **Geometric growth** — amortized constant append
- Placement **new** / explicit destructor for manual construction
- Prefer **`std::vector`** unless special allocator needs

**Next:** [Linked Lists](02-linked-lists.md)
