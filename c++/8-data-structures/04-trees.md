# Chapter: Trees

**Trees** are hierarchical structures — binary search trees, heaps, and balanced trees power maps and priority queues.

## Binary Tree Node

```cpp
template<typename T>
struct TreeNode {
    T value;
    TreeNode* left{nullptr};
    TreeNode* right{nullptr};
};
```

## Traversals

```cpp
template<typename T, typename Fn>
void inorder(TreeNode<T>* node, Fn visit) {
    if (!node) return;
    inorder(node->left, visit);
    visit(node->value);
    inorder(node->right, visit);
}

// preorder: visit, left, right
// postorder: left, right, visit
// level-order: BFS with queue
```

| Order | Use |
|-------|-----|
| Inorder | BST → sorted sequence |
| Preorder | copy tree, prefix expressions |
| Postorder | delete tree, postfix |
| Level-order | BFS, print by depth |

## Binary Search Tree (BST)

```cpp
template<typename T>
class BST {
    struct Node {
        T key;
        Node* left{nullptr};
        Node* right{nullptr};
    };
    Node* root_{nullptr};

    Node* insert(Node* n, const T& key) {
        if (!n) return new Node{key};
        if (key < n->key) n->left = insert(n->left, key);
        else if (key > n->key) n->right = insert(n->right, key);
        return n;
    }

public:
    void insert(const T& key) { root_ = insert(root_, key); }

    bool contains(const T& key) const {
        const Node* cur = root_;
        while (cur) {
            if (key == cur->key) return true;
            cur = (key < cur->key) ? cur->left : cur->right;
        }
        return false;
    }
};
```

Average O(log n); **degenerate** to O(n) if sorted input.

## Balanced Trees — `std::map`

Red-black tree inside `std::map` / `std::set` — guaranteed O(log n).

```cpp
std::map<int, std::string> m;
m[42] = "answer";
```

Implementing AVL/red-black is interview material; use STL in production.

## Heap (Complete Binary Tree in Array)

```cpp
template<typename T, typename Compare = std::less<T>>
class MinHeap {
    std::vector<T> data_;
    Compare cmp_;

    void sift_up(std::size_t i) {
        while (i > 0) {
            std::size_t parent = (i - 1) / 2;
            if (!cmp_(data_[i], data_[parent])) break;
            std::swap(data_[i], data_[parent]);
            i = parent;
        }
    }

    void sift_down(std::size_t i) {
        std::size_t n = data_.size();
        while (true) {
            std::size_t left = 2 * i + 1, right = left + 1, smallest = i;
            if (left < n && cmp_(data_[left], data_[smallest])) smallest = left;
            if (right < n && cmp_(data_[right], data_[smallest])) smallest = right;
            if (smallest == i) break;
            std::swap(data_[i], data_[smallest]);
            i = smallest;
        }
    }

public:
    void push(T value) {
        data_.push_back(std::move(value));
        sift_up(data_.size() - 1);
    }

    T pop() {
        T top = std::move(data_.front());
        data_.front() = std::move(data_.back());
        data_.pop_back();
        if (!data_.empty()) sift_down(0);
        return top;
    }
};
```

## Spark Engine in Practice

**Scene hierarchy** — `GameObject` forms an N-ary tree:

```cpp
GameObject* parent = nullptr;
Array<GameObject*> children;
bool IsActiveInHierarchy() const;  // walks ancestors to root
```

**UI tree view** — `SparkTreeView` stores flat nodes with parent indices, then DFS to build visible rows:

```cpp
void VisitNode(int id, int depth) {
    visibleRows.PushBack(VisibleRow{id, depth});
    if (!nodes[id].expanded) return;
    for (int child : nodeChildren[id]) {
        VisitNode(child, depth + 1);
    }
}
```

Sorted order uses `std::stable_sort` on `Array` data — not a BST. Spark relies on standard algorithms over hand-rolled balanced trees.

## Chapter Summary

- Know **four traversals** — inorder for BST sorted order
- **BST** — simple; balance for guarantees (`map`/`set`)
- **Heap** — array-backed; `priority_queue` wrapper
- Prefer **`std::map`/`set`** over hand-rolled balanced trees

**Next:** [Hash Tables](05-hash-tables.md)
