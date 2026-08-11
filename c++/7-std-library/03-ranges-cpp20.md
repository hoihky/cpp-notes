# Chapter: Ranges (C++20)

**Ranges** modernize STL with composable views, lazy evaluation, and clearer syntax.

## Basic Range Usage

```cpp
#include <ranges>
#include <vector>
#include <algorithm>

std::vector<int> v{1, 2, 3, 4, 5, 6};

auto evens = v
    | std::views::filter([](int n) { return n % 2 == 0; })
    | std::views::transform([](int n) { return n * n; });

for (int x : evens) {
    std::println("{}", x);  // 4, 16, 36
}
```

**Lazy** — work done per iteration, not upfront.

## Views vs Actions

| | Views | Actions (experimental / some in std) |
|---|-------|--------------------------------------|
| Mutate source? | No | Can sort container in place |
| Chainable | Yes | Limited |

## Common Views

```cpp
auto taken = v | std::views::take(3);
auto dropped = v | std::views::drop(2);
auto reversed = v | std::views::reverse;

std::vector<int> a{1, 2, 3};
std::vector<int> b{4, 5};
auto zipped = std::views::zip(a, b);

auto iota = std::views::iota(0, 10);  // 0..9
```

## `std::ranges` Algorithms

```cpp
std::ranges::sort(v);
std::ranges::copy(evens, std::ostream_iterator<int>(std::cout, " "));

bool ok = std::ranges::all_of(v, [](int n) { return n > 0; });
```

Projections and ranges as first arguments:

```cpp
std::ranges::sort(staff, {}, &Employee::salary);
```

## Range Concepts

```cpp
template<std::ranges::range R>
void print_all(R&& r) {
    for (auto&& x : r) std::println("{}", x);
}
```

## `std::span` (C++20) — Non-Owning View

```cpp
void process(std::span<const int> data) {
    for (int x : data) { /* ... */ }
}

std::vector<int> v{1, 2, 3};
process(v);
process({1, 2, 3});  // from array / initializer
```

## Pipelines Readability

```cpp
auto result = get_records()
    | std::views::filter(is_valid)
    | std::views::transform(extract_id)
    | std::views::take(100);
```

## Spark Engine in Practice

Spark predates heavy `std::ranges` adoption and instead implements **composable iteration** through template member functions:

```cpp
world.ForEachGameObjectWithComponents<MeshComponent, MaterialComponent>(
    [](GameObject* obj) { /* draw */ });

scene.ForEachDrawableInViewFrustum(viewProj, [&](/* ... */) { /* ... */ });
```

Compare to a ranges pipeline: `objects() | views::filter(...) | views::transform(...)`. Spark's `ForEach*` methods are **eager**; ranges views are **lazy**. For a game frame loop, eager iteration with early-exit is often clearer.

For **non-owning spans**, Spark passes `Array::GetData()` + `GetSize()` to `std::sort` — the same contract as `std::span<T>`. `Utf8StringView` is Spark's `string_view`.

## Chapter Summary

- **Views** compose with `|` — lazy, non-owning
- **`std::ranges::`** algorithms work on ranges directly
- **`std::span`** — safe pointer+length for arrays/vectors
- Prefer ranges for readable data pipelines

**Next:** [Utility Types — optional, variant, any](04-utility-types-optional-variant.md)
