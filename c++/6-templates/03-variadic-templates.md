# Chapter: Variadic Templates

**Variadic templates** accept any number of template arguments — power behind `std::tuple`, `std::print`, and `emplace`.

## Parameter Packs

```cpp
template<typename... Args>
void log(Args&&... args) {
    (std::println("{}", std::forward<Args>(args)), ...);  // C++17 fold
}

log(1, "hi", 3.14);
```

`Args...` is a **template parameter pack**; `args...` is a **function parameter pack**.

## Expanding Packs

```cpp
template<typename... Ts>
auto sum(Ts... values) {
    return (values + ...);  // unary right fold
}

sum(1, 2, 3, 4);  // 10
```

| Fold | Syntax |
|------|--------|
| Unary right | `(args op ...)` |
| Unary left | `(... op args)` |
| Binary right | `(init op ... op args)` |

## Recursive Pattern (Pre-C++17)

```cpp
template<typename T>
T sum(T v) { return v; }

template<typename T, typename... Rest>
T sum(T first, Rest... rest) {
    return first + sum(rest...);
}
```

## Variadic Class — `tuple` Sketch

```cpp
template<typename... Ts>
struct Tuple;

template<>
struct Tuple<> {};

template<typename Head, typename... Tail>
struct Tuple<Head, Tail...> {
    Head head;
    Tuple<Tail...> tail;
};
```

Use `std::tuple` in production.

## `sizeof...`

```cpp
template<typename... Args>
constexpr std::size_t count = sizeof...(Args);
static_assert(count<int, double, char> == 3);
```

## Perfect Forwarding with Variadics

```cpp
template<typename T, typename... Args>
std::unique_ptr<T> make_unique(Args&&... args) {
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));
}
```

## `std::apply` (C++17)

```cpp
auto t = std::make_tuple(1, 2.0, "x");
std::apply([](int a, double b, const char* c) {
    std::println("{} {} {}", a, b, c);
}, t);
```

## Spark Engine in Practice

Spark's ECS queries are built on **variadic templates** — the same technique behind `std::tuple`, `std::apply`, and `std::make_unique`.

`GameWorld::ForEachGameObjectWithComponents` takes a parameter pack of component types:

```cpp
// spark/include/spark/scene/GameWorld.hpp
template<typename... ComponentTypes, typename Fn>
void ForEachGameObjectWithComponents(Fn&& fn, const GameObjectQueryFilter& filter = {}) {
    ForEachGameObject([&](GameObject* object) {
        if (GameObjectHasAllComponents<ComponentTypes...>(object)) {
            fn(object);
        }
    }, filter);
}
```

Usage reads like a query language:

```cpp
world.ForEachGameObjectWithComponents<MeshComponent, MaterialComponent>(
    [](GameObject* obj) {
        // only objects with BOTH components
    });
```

The helper `GameObjectHasAllComponents` uses **recursive variadic templates** with `if constexpr`:

```cpp
// spark/include/spark/ecs/GameObjectQuery.hpp
template<typename... ComponentTypes>
bool GameObjectHasAllComponents(const GameObject* object) noexcept {
    if constexpr (sizeof...(ComponentTypes) == 0) {
        return object != nullptr;
    } else {
        return GameObjectQueryDetail::HasAllComponents<ComponentTypes...>(object);
    }
}
```

The empty pack (`sizeof... == 0`) is the base case — same pattern as recursive `count` in this chapter. `MakeUnique<T, Args...>` and `Engine::NewGame<GameType, Args...>` use the same `typename... Args` syntax for constructor forwarding.

## Chapter Summary

- **`typename... Args`** — variadic template parameters
- **Fold expressions** (C++17) replace most recursion
- Foundation of **`tuple`**, **`emplace`**, **`format`**
- Combine with **`std::forward`** for perfect forwarding

**Next:** [Concepts and Constraints (C++20)](04-concepts-and-constraints.md)
