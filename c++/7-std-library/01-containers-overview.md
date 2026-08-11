# Chapter: STL Containers Overview

The C++ **standard library containers** manage collections with well-defined complexity guarantees and iterator interfaces.

## Container Categories

```mermaid
flowchart TB
    Seq[Sequence] --> V[vector]
    Seq --> D[deque]
    Seq --> L[list]
    Seq --> F[forward_list]
    Seq --> A[array]
    Assoc[Associative] --> S[set / map]
    Assoc --> US[unordered_set / unordered_map]
    Adapt[Adaptors] --> St[stack]
    Adapt --> Q[queue]
    Adapt --> PQ[priority_queue]
```

## `std::vector` — Default Choice

```cpp
std::vector<int> v{1, 2, 3};
v.push_back(4);
v.emplace_back(5);
v.reserve(1000);  // avoid reallocations

for (int x : v) { /* ... */ }
```

| Operation | Amortized |
|-----------|-----------|
| `push_back` | O(1) |
| `operator[]` | O(1) |
| Insert middle | O(n) |
| Search unsorted | O(n) |

Contiguous memory — cache-friendly.

## `std::deque`

Double-ended queue — O(1) push front/back; not contiguous.

## `std::list` / `forward_list`

Doubly / singly linked — O(1) splice, bad cache locality. Rare in modern code unless stable iterators required during mutation.

## `std::array`

```cpp
std::array<int, 4> a{1, 2, 3, 4};
static_assert(a.size() == 4);
```

Fixed size on stack — no heap.

## `std::map` / `std::set` — Ordered Associative

Red-black tree — sorted by key:

```cpp
std::map<std::string, int> scores;
scores["alice"] = 100;
auto it = scores.find("bob");

std::set<int> unique_ids{3, 1, 4};  // iterates sorted
```

| Operation | Complexity |
|-----------|------------|
| insert/find/erase | O(log n) |

## `std::unordered_map` / `unordered_set` — Hash

```cpp
std::unordered_map<std::string, int> cache;
cache.reserve(1024);  // reduce rehash

struct Point { int x, y; };
struct Hash {
    std::size_t operator()(Point p) const noexcept {
        return std::hash<int>{}(p.x) ^ (std::hash<int>{}(p.y) << 1);
    }
};
```

Average O(1) lookup; requires `hash` + `==` for custom keys.

## Container Adaptors

```cpp
std::stack<int> st;
st.push(1);
st.pop();

std::priority_queue<int> pq;  // max-heap by default
pq.push(3);
pq.top();
```

Built on underlying `deque` or `vector` by default.

## Choosing a Container

| Need | Container |
|------|-----------|
| Default sequence | `vector` |
| Frequent front insert | `deque` |
| Sorted unique keys | `set` |
| Key-value sorted | `map` |
| Fast lookup, no order | `unordered_map` |
| Fixed size | `array` |

## Iterator Invalidation (`vector`)

| Operation | Invalidates |
|-----------|-------------|
| `push_back` / resize | All if reallocate |
| erase | From erase point onward |

Don't hold iterators across `push_back` without `reserve`.

## Spark Engine in Practice

Spark reimplements the core STL containers rather than depending on all of `<vector>`, `<unordered_map>`, etc. The mapping to standard types is direct:

| Spark type | STL equivalent | Used for |
|------------|----------------|----------|
| `Array<T>` | `std::vector<T>` | Components, children, pending jobs, pixel buffers |
| `HashMap<K,V>` | `std::unordered_map` | Asset load states, texture lookup |
| `LinkedList<T>` | `std::list<T>` | Hash bucket chains |
| `Utf8String` | `std::string` | Entity names, paths, tags |
| `UniquePtr<T>` | `std::unique_ptr<T>` | Entity/component ownership |
| `SharedPtr<T>` | `std::shared_ptr<T>` | Shared meshes, textures |

`GameWorld` stores entities as `Array<UniquePtr<GameObject>>` — contiguous ownership like `vector<unique_ptr<GameObject>>`.

`GameObject::children` is `Array<GameObject*>` — non-owning pointers (like storing raw pointers into a `vector`).

`HashMap` uses `Array<HashMapNode*>` for buckets — the same "vector of bucket heads" layout as many `unordered_map` implementations.

Spark still uses STL containers where they add clear value: `std::thread`, `std::mutex`, `std::function`, and algorithms like `std::sort` on `Array` data via `.GetData()`.

Reading Spark's containers teaches **why** `vector` is the default — `Array` is literally the same design with engine-local naming.

## Chapter Summary

- **`vector`** first for sequences
- **`unordered_map`** for hash lookups; **`map`** when sorted order needed
- Know **complexity** and **iterator invalidation**
- **`array`** for fixed-size stack buffers

**Next:** [Algorithms and Iterators](02-algorithms-and-iterators.md)
