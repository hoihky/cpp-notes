# Chapter: Utility Types — optional, variant, any

C++17 added **sum types** and **optional values** — express absence and alternatives without pointers or magic sentinels.

## `std::optional<T>`

```cpp
#include <optional>

std::optional<int> parse_int(std::string_view s) {
    try {
        return std::stoi(std::string{s});
    } catch (...) {
        return std::nullopt;
    }
}

if (auto v = parse_int("42")) {
    std::println("{}", *v);
}

std::optional<Widget> ow;
ow.emplace(arg1, arg2);  // construct in place
ow.reset();
```

| Pattern | Replaces |
|---------|----------|
| `optional<T>` | `nullptr`, `-1`, magic values |
| `value_or(default)` | `?:` chains |

```cpp
int x = opt.value_or(0);
opt.value();  // throws if empty
*opt;         // UB if empty — check first
```

## `std::variant<Types...>`

Type-safe union — exactly one alternative active:

```cpp
#include <variant>

using Value = std::variant<int, double, std::string>;

Value v = 42;
v = 3.14;
v = "hello";

std::visit([](auto&& arg) {
    using T = std::decay_t<decltype(arg)>;
    if constexpr (std::is_same_v<T, int>)
        std::println("int {}", arg);
    else if constexpr (std::is_same_v<T, std::string>)
        std::println("str {}", arg);
}, v);

std::get<std::string>(v);
std::get_if<int>(&v);
```

### `std::variant` for Errors (pre-`expected`)

```cpp
using Result = std::variant<Success, ErrorCode>;

Result r = do_work();
if (std::holds_alternative<ErrorCode>(r)) { /* handle */ }
```

C++23 `std::expected` is clearer for error handling.

## `std::any`

```cpp
#include <any>

std::any a = 42;
a = std::string{"hi"};

if (a.type() == typeid(int))
    std::println("{}", std::any_cast<int>(a));
```

Any **copyable** type; heap allocation typical. Slower than `variant` — use when set of types is open.

## `std::expected<T, E>` (C++23)

```cpp
#include <expected>

std::expected<int, std::string> div(int a, int b) {
    if (b == 0) return std::unexpected("div by zero");
    return a / b;
}

if (auto r = div(10, 2)) {
    std::println("{}", *r);
} else {
    std::println("err: {}", r.error());
}
```

## `std::pair` / `std::tuple`

```cpp
auto [key, value] = *map.begin();  // structured bindings

std::tuple<int, std::string, double> t{1, "a", 3.14};
std::get<1>(t);
```

## Afire Engine in Practice

Afire largely **does not use** `std::optional`, `std::variant`, or `std::expected` — instead it uses patterns that predate or avoid those types:

| Utility | Afire equivalent | Example |
|---------|------------------|---------|
| `optional<T>` | Nullable pointer | `GetComponent<T>()` returns `T*` or `nullptr` |
| `variant<A,B,C>` | Virtual hierarchy + `Kind()` enum | `GameComponent` + `ComponentKind` |
| `expected<T,E>` | `bool` return + out-parameter | `Mesh::TryLoadFromGltf(..., &texture)` |
| `any` | `std::function` or virtual interface | `HealthComponent::SetOnDeath(std::function<...>)` |

**Nullable pointer as optional:**

```cpp
if (auto* health = object->GetComponent<HealthComponent>()) {
    health->ApplyDamage(amount);
}
```

This is the pre-C++17 idiom `optional` replaced for heap objects — `nullptr` means "not found."

**Enum discriminator instead of variant:**

```cpp
[[nodiscard]] virtual ComponentKind Kind() const noexcept = 0;
// MeshComponent::TypeKind == ComponentKind::Mesh
```

`TryGetComponentByKind(ComponentKind)` dispatches without `std::visit` — open set of types via virtual functions.

**Try-pattern instead of expected:**

```cpp
bool ok = Mesh::TryLoadFromGltf(path, *mesh, &tex);
if (!ok) { /* handle error */ }
```

When reading Afire, ask whether `optional`/`variant` would simplify the code — often the pointer + enum approach wins in performance-critical engine paths where avoiding extra branches and heap allocations matters.

## Chapter Summary

- **`optional`** — value or nothing
- **`variant`** — one of several types; use with **`visit`**
- **`expected`** — value or error (C++23)
- **`any`** — type-erased value; last resort

**Next:** [Strings, string_view, and format](05-strings-views-format.md)
