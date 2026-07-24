---
title: Linked Lists
order: 2
---

# Chapter: Linked Lists

**Linked lists** chain nodes with pointers — O(1) insert/erase at known position, no reallocation, poor cache locality.

## Singly Linked List Node

```cpp
template<typename T>
struct Node {
    T value;
    Node* next{nullptr};
};
```

## Intrusive vs Non-Intrusive

| Non-intrusive | Intrusive (`list` hook in object) |
|---------------|-----------------------------------|
| Separate node type | Object embeds `next`/`prev` |
| Extra allocation per element | No per-node heap block |

`std::list` is non-intrusive doubly linked.

## Singly Linked List Class

```cpp
template<typename T>
class SinglyLinkedList {
    Node<T>* head_{nullptr};

public:
    ~SinglyLinkedList() {
        while (head_) {
            Node<T>* next = head_->next;
            delete head_;
            head_ = next;
        }
    }

    void push_front(T value) {
        auto* node = new Node<T>{std::move(value), head_};
        head_ = node;
    }

    void pop_front() {
        if (!head_) return;
        Node<T>* old = head_;
        head_ = head_->next;
        delete old;
    }
};
```

**Rule of Five** if copy needed — or delete copy, move-only.

## Doubly Linked List

```cpp
template<typename T>
struct DNode {
    T value;
    DNode* prev{nullptr};
    DNode* next{nullptr};
};
```

`std::list` — O(1) `splice`, stable iterators on insert/erase (not on elements they point to if that element erased).

## Complexity

| Operation | Singly | Doubly (`list`) |
|-----------|--------|-----------------|
| Push front | O(1) | O(1) |
| Push back | O(1) with tail ptr | O(1) |
| Insert at iterator | O(1) | O(1) |
| Find by value | O(n) | O(n) |
| Random access | O(n) | O(n) |

## When to Use Lists

- Frequent middle insert/erase **with iterator**
- Must preserve element addresses (no reallocation)
- **Rare** in modern C++ — `vector` wins most benchmarks due to cache

## `forward_list`

Singly linked, minimal size — use when only forward traversal and size matters.

## Modern Alternative

`std::vector` + erase-remove for batch deletes; **batch allocate** nodes if list semantics required.

## Chapter Summary

- Lists trade **cache** for **O(1) splice**
- **`std::list`** / **`forward_list`** for standard implementations
- Prefer **`vector`** unless you need stable addresses or frequent middle splice

**Next:** [Stacks and Queues](03-stacks-and-queues.html)
