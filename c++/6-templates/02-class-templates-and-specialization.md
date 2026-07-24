---
title: Class Templates and Specialization
order: 2
---

# Chapter: Class Templates and Specialization

**Class templates** define families of classes; **specialization** customizes behavior for specific types.

## Class Template Basics

```cpp
template<typename T>
class Stack {
    std::vector<T> data_;
public:
    void push(const T& value) { data_.push_back(value); }
    void push(T&& value) { data_.push_back(std::move(value)); }

    T pop() {
        T top = std::move(data_.back());
        data_.pop_back();
        return top;
    }

    bool empty() const { return data_.empty(); }
};

Stack<int> ints;
Stack<std::string> names;
```

## Member Templates

```cpp
template<typename T>
class Box {
    T value_;
public:
    template<typename U>
    Box(U&& u) : value_{std::forward<U>(u)} {}  // converting ctor
};
```

## Partial Specialization (Classes Only)

```cpp
template<typename T>
class Storage {
    T value_;
public:
    void save(T v) { value_ = std::move(v); }
};

template<typename T>
class Storage<T*> {  // partial — pointers only
    T* ptr_{nullptr};
public:
    void save(T* p) { ptr_ = p; }
};
```

Functions cannot be partially specialized — use overloads instead.

## Full Specialization

```cpp
template<>
class Storage<bool> {
    unsigned char bits_;
    // compact bit storage
};
```

## Template Template Parameters

```cpp
template<typename T, template<typename> class Container = std::vector>
class Adapter {
    Container<T> c_;
};
```

## CTAD (C++17)

```cpp
std::pair p{1, 2.0};       // pair<int, double>
std::vector v{1, 2, 3};    // vector<int>
Stack s{1, 2};             // if deduction guides defined

template<typename T>
Stack(std::initializer_list<T>) -> Stack<T>;
```

## `static` Members in Templates

```cpp
template<typename T>
struct Counter {
    static inline int count{0};  // C++17 inline
    Counter() { ++count; }
};

template<typename T>
int Counter<T>::count = 0;  // pre-C++17 definition required
```

Each `Counter<T>` has its own `count`.

## Chapter Summary

- **Class templates** parameterize types across the whole class
- **Partial/full specialization** for type-specific implementations
- **CTAD** deduces template args from constructors
- Member templates enable generic constructors/assignments

**Next:** [Variadic Templates](03-variadic-templates.html)
