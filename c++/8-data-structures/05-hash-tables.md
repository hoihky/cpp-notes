# Chapter: Hash Tables

**Hash tables** offer average **O(1)** insert, lookup, and erase — backing `std::unordered_map` and `std::unordered_set`.

## Core Idea

```mermaid
flowchart LR
    Key[key] --> Hash[hash function]
    Hash --> Index[bucket index]
    Index --> Bucket[chain or open addressing]
```

1. **Hash** key → `size_t`
2. **Index** = hash % bucket_count
3. Store in **bucket** — handle collisions

## Separate Chaining

```cpp
template<typename K, typename V>
class HashMap {
    struct Entry {
        K key;
        V value;
        Entry* next{nullptr};
    };
    std::vector<Entry*> buckets_;
    std::size_t size_{0};

    std::size_t index(const K& key) const {
        return std::hash<K>{}(key) % buckets_.size();
    }

    void rehash() {
        if (size_ < buckets_.size() * 2) return;
        std::vector<Entry*> new_buckets(buckets_.size() * 2, nullptr);
        for (Entry* head : buckets_) {
            while (head) {
                Entry* next = head->next;
                std::size_t i = std::hash<K>{}(head->key) % new_buckets.size();
                head->next = new_buckets[i];
                new_buckets[i] = head;
                head = next;
            }
        }
        buckets_ = std::move(new_buckets);
    }

public:
    explicit HashMap(std::size_t n = 16) : buckets_(n, nullptr) {}

    void insert(K key, V value) {
        rehash();
        std::size_t i = index(key);
        for (Entry* e = buckets_[i]; e; e = e->next) {
            if (e->key == key) { e->value = std::move(value); return; }
        }
        auto* entry = new Entry{std::move(key), std::move(value), buckets_[i]};
        buckets_[i] = entry;
        ++size_;
    }

    V* find(const K& key) {
        for (Entry* e = buckets_[index(key)]; e; e = e->next)
            if (e->key == key) return &e->value;
        return nullptr;
    }
};
```

## Load Factor and Rehash

When `size / buckets > max_load_factor` (default 1.0 for `unordered_map`), **rehash** — O(n) but amortized O(1).

## `std::unordered_map`

```cpp
std::unordered_map<std::string, int> word_count;
word_count.reserve(10000);

for (const auto& word : words)
    ++word_count[word];

word_count.insert({"key", 42});
auto it = word_count.find("key");
```

## Custom Key Requirements

```cpp
struct Point { int x, y; };

struct PointHash {
    std::size_t operator()(Point p) const noexcept {
        return (std::hash<int>{}(p.x) << 1) ^ std::hash<int>{}(p.y);
    }
};

struct PointEq {
    bool operator()(Point a, Point b) const noexcept {
        return a.x == b.x && a.y == b.y;
    }
};

std::unordered_map<Point, int, PointHash, PointEq> grid;
```

C++20: specialize `std::hash` for custom types (document stability).

## Open Addressing

Probing sequences (linear, quadratic) store entries in table array — better cache, sensitive to load factor. `absl::flat_hash_map`, `ska::flat_hash_map` use open addressing.

## `unordered_map` vs `map`

| | `unordered_map` | `map` |
|---|-----------------|-------|
| Order | None | Sorted by key |
| Average lookup | O(1) | O(log n) |
| Worst case | O(n) collisions | O(log n) |
| Iterator stability | Rehash invalidates | Stable |

## Spark Engine in Practice

Spark's `HashMap<K, V, Hasher, KeyEq>` uses **separate chaining** — the same collision strategy as `std::unordered_map`:

```cpp
// spark/include/spark/core/HashMap.hpp
template<typename K, typename V,
         typename Hasher = DefaultHash<K>,
         typename KeyEq = DefaultKeyEqual<K>>
class HashMap {
    Array<HashMapNode<K, V>*> buckets;  // each bucket is a linked list
    std::size_t numEntries = 0;
};
```

Each `HashMapNode` holds `key`, `value`, and `next` pointer — classic bucket chaining.

`GameWorldAssetLoader` tracks load state per asset with a custom key type:

```cpp
struct JobKey {
    Utf8String path;
    AssetLoadJobKind kind;
    bool operator==(const JobKey& o) const noexcept { /* ... */ }
};

struct JobKeyHasher {
    std::size_t operator()(const JobKey& k) const noexcept {
        // djb2-style hash over kind + path bytes
    }
};

HashMap<JobKey, AssetLoadState, JobKeyHasher> states;
```

This is exactly the **custom hash + equality** pattern from this chapter — composite keys need both functors. The loader's `states` map is accessed from both the main thread (`Pump`) and the worker thread (`WorkerLoop`), always under `std::mutex` — hash table correctness depends on external synchronization, just like `std::unordered_map`.

`HashMap` is move-only (copy deleted) — ownership of the bucket array transfers with move semantics, matching `UniquePtr` and `Array` policies elsewhere in Spark.

## Chapter Summary

- **Hash + bucket** + **collision resolution**
- **Rehash** when load factor grows
- Use **`std::unordered_map`** with custom hash/eq for composite keys
- Choose **`map`** when sorted iteration needed

**Next:** [Graphs](06-graphs.md)
