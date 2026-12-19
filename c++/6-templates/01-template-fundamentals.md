# Chapter: Template Fundamentals

**Templates** enable generic programming — write code once that works for many types, resolved at **compile time**.

## Function Templates

```cpp
template<typename T>
T max_val(T a, T b) {
    return (a < b) ? b : a;
}

int m1 = max_val(3, 5);
double m2 = max_val(2.5, 1.1);
```

Compiler **instantiates** `max_val<int>` and `max_val<double>` separately.

## Template Argument Deduction

```cpp
max_val(3, 5);           // T = int
max_val(3.0, 5);         // error — T ambiguous (int vs double)
max_val<double>(3, 5);   // OK — explicit T
```

## Multiple Template Parameters

```cpp
template<typename T, typename U>
auto add(T a, U b) -> decltype(a + b) {
    return a + b;
}

// C++14 — return type deduction
template<typename T, typename U>
auto add(T a, U b) {
    return a + b;
}
```

## Non-Type Template Parameters

```cpp
template<typename T, std::size_t N>
struct FixedArray {
    T data_[N];
    constexpr std::size_t size() const { return N; }
};

FixedArray<int, 4> arr{};
```

Also pointers, references (with linkage), `auto` NTTP (C++17).

## Template Specialization (Preview)

```cpp
template<typename T>
struct is_pointer { static constexpr bool value = false; };

template<typename T>
struct is_pointer<T*> { static constexpr bool value = true; };
```

Full treatment in next chapter.

## `typename` vs `class`

In template params, `typename T` and `class T` are **equivalent**.

Inside templates, `typename` disambiguates dependent types:

```cpp
template<typename T>
void f(T x) {
    typename T::iterator it;  // T::iterator is type, not value
}
```

## Instantiation Model

```cpp
// header — usually must define templates here
template<typename T>
void foo(T x) { /* ... */ }

// or explicit instantiation in .cpp
template void foo<int>(int);
```

Templates typically live in **headers** — compiler needs full definition to instantiate.

## `constexpr if` (C++17)

```cpp
template<typename T>
auto get_value(T t) {
    if constexpr (std::is_pointer_v<T>)
        return *t;
    else
        return t;
}
```

Compile-time branch — discarded branch not instantiated.

## Afire Engine in Practice

Templates are everywhere in Afire — not as metaprogramming tricks, but as everyday factories and queries.

`Engine::NewGame` is a static factory template:

```cpp
template<typename GameType, typename... Args>
static UniquePtr<IGame> NewGame(Args&&... args) {
    return UniquePtr<IGame>(new GameType(Forward<Args>(args)...));
}
```

Usage: `auto game = Engine::NewGame<Connect3Demo>();` — the compiler generates a constructor call for exactly that game type.

`GameObject::AddComponent<T, Args...>` combines a type constraint (`static_assert(std::is_base_of_v<GameComponent, T>)`) with perfect forwarding — one function handles `AddComponent<MeshComponent>()`, `AddComponent<HealthComponent>(100)`, etc.

`VulkanRendererGpu::RunOneTimeCommands<Fn>` wraps a lambda in a one-shot command buffer — the template deduces `Fn`, records GPU commands, submits, and waits. No `std::function` overhead unless you need type erasure.

`RegisterHandler<HandlerT>` in `ComponentSnapshotRegistry` registers a concrete handler as `UniquePtr<IComponentSnapshotHandler>`:

```cpp
template<typename HandlerT>
void RegisterHandler() {
  handlers.PushBack(MakeUnique<HandlerT>());
}
```

Each call site picks the handler type; the registry stores the common base pointer.

## Chapter Summary

- **Function templates** generate type-specific functions at compile time
- Deduction picks `T`; explicit `<T>` when needed
- Templates usually defined in **headers**
- **`if constexpr`** for compile-time branches

**Next:** [Class Templates and Specialization](02-class-templates-and-specialization.md)
