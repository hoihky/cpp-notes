---
title: Containers Overview
order: 1
---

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

## Chapter Summary

- **`vector`** first for sequences
- **`unordered_map`** for hash lookups; **`map`** when sorted order needed
- Know **complexity** and **iterator invalidation**
- **`array`** for fixed-size stack buffers

**Next:** [Algorithms and Iterators](02-algorithms-and-iterators.html)
