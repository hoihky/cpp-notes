# Chapter: Algorithms and Iterators

STL **algorithms** operate on **iterator ranges** — half-open `[begin, end)` — decoupling logic from container type.

## Iterator Categories

| Category | Capabilities | Example |
|----------|--------------|---------|
| Input | Read once, forward | `istream_iterator` |
| Forward | Read multi-pass | `forward_list` |
| Bidirectional | `--` | `list`, `map` |
| Random access | `+`, `[]` | `vector`, `deque` |
| Contiguous (C++20) | `data()` contiguous | `vector`, `array` |

```cpp
std::vector<int> v{3, 1, 4, 1, 5};

auto it = v.begin();
*it = 10;
++it;
it += 2;  // random access only
```

## Common Algorithms

```cpp
#include <algorithm>
#include <numeric>

std::sort(v.begin(), v.end());
auto it = std::find(v.begin(), v.end(), 4);
bool has = std::binary_search(v.begin(), v.end(), 4);  // sorted only

int sum = std::accumulate(v.begin(), v.end(), 0);
auto mnmx = std::minmax_element(v.begin(), v.end());

std::vector<int> out(v.size());
std::transform(v.begin(), v.end(), out.begin(),
    [](int x) { return x * 2; });

v.erase(std::remove_if(v.begin(), v.end(),
    [](int x) { return x % 2 == 0; }), v.end());
```

## Lambdas with Algorithms

```cpp
struct Employee { std::string name; int salary; };
std::vector<Employee> staff;

std::sort(staff.begin(), staff.end(),
    [](const Employee& a, const Employee& b) {
        return a.salary > b.salary;
    });
```

## `std::invoke` and Projections (C++20)

```cpp
std::sort(staff.begin(), staff.end(), {},
    &Employee::salary);  // projection — compare by field
```

## Iterator Invalidation Reminder

Algorithms that **write** through iterators need enough capacity:

```cpp
std::vector<int> v{1, 2, 3};
// std::rotate, std::partition mutate in place
```

## `std::erase` / `std::erase_if` (C++20)

```cpp
std::erase(v, 3);  // remove all 3s
std::erase_if(v, [](int x) { return x < 0; });
```

Cleaner than erase-remove idiom for containers.

## Execution Policies (C++17)

```cpp
#include <execution>
std::sort(std::execution::par, v.begin(), v.end());
```

Parallel versions — require thread-safe element access.

## Spark Engine in Practice

Spark uses STL algorithms on its custom `Array` containers via raw pointer ranges — the same iterator interface `std::sort` expects:

**Sort selected indices** in `SparkMultiSelectList`:

```cpp
// spark/src/spark/ui/spark/controls/SparkMultiSelectList.cpp
std::sort(selected.GetData(), selected.GetData() + selected.GetSize());
```

**Stable sort components by update priority** before each frame:

```cpp
// spark/src/spark/ecs/GameObject.cpp
std::stable_sort(order.GetData(), order.GetData() + order.GetSize(),
    [this](const std::size_t a, const std::size_t b) {
        return components[a]->UpdatePriority() < components[b]->UpdatePriority();
    });
```

`stable_sort` preserves relative order among equal-priority components — important when animation drivers and playback must stay ordered.

**Shadow candidate sorting** in `VulkanPunctualShadowPass.cpp` ranks lights by priority before allocating shadow maps.

**`ForEach` templates** — Spark's `GameWorld::ForEachGameObject` and `Scene::ForEachDrawable` are hand-rolled iteration with lambdas — the pre-ranges style:

```cpp
world.ForEachActiveGameObject([&](GameObject* o) {
    if (auto* mesh = o->GetComponent<MeshComponent>()) { /* ... */ }
});
```

This is equivalent to `std::for_each` over a filtered range, but written before (or instead of) C++20 ranges — same algorithm, explicit callback.

## Chapter Summary

- Algorithms take **`[begin, end)`** ranges
- Prefer **`std::sort`**, **`find`**, **`transform`** over hand loops
- Match iterator category to algorithm requirements
- C++20 **`std::erase`** simplifies removal

**Next:** [Ranges (C++20)](03-ranges-cpp20.md)
