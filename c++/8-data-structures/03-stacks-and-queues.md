# Chapter: Stacks and Queues

**Stacks** (LIFO) and **queues** (FIFO) are fundamental abstract data types with simple implementations.

## Stack ADT

Operations: `push`, `pop`, `top`, `empty` — all O(1) with vector or list backend.

```cpp
template<typename T>
class Stack {
    std::vector<T> data_;
public:
    void push(T value) { data_.push_back(std::move(value)); }
    void pop() {
        if (data_.empty()) throw std::underflow_error("pop");
        data_.pop_back();
    }
    T& top() { return data_.back(); }
    const T& top() const { return data_.back(); }
    bool empty() const { return data_.empty(); }
};
```

**`std::stack`** — adaptor over `deque` (default) or `vector`:

```cpp
std::stack<int> st;
st.push(1);
st.top();
st.pop();
```

## Queue ADT

FIFO: `enqueue` back, `dequeue` front.

```cpp
template<typename T>
class Queue {
    std::deque<T> data_;
public:
    void enqueue(T value) { data_.push_back(std::move(value)); }
    void dequeue() {
        if (data_.empty()) throw std::underflow_error("dequeue");
        data_.pop_front();
    }
    T& front() { return data_.front(); }
    bool empty() const { return data_.empty(); }
};
```

**`std::queue`** — adaptor over `deque`.

## Circular Buffer Queue (Fixed Capacity)

```cpp
template<typename T, std::size_t N>
class RingQueue {
    std::array<T, N> buf_{};
    std::size_t head_{0}, tail_{0}, count_{0};

public:
    bool push(T value) {
        if (count_ == N) return false;
        buf_[tail_] = std::move(value);
        tail_ = (tail_ + 1) % N;
        ++count_;
        return true;
    }

    std::optional<T> pop() {
        if (count_ == 0) return std::nullopt;
        T value = std::move(buf_[head_]);
        head_ = (head_ + 1) % N;
        --count_;
        return value;
    }
};
```

Common in embedded, audio, lock-free SPSC queues.

## Priority Queue

Max-heap by default:

```cpp
std::priority_queue<int> pq;
pq.push(3);
pq.push(1);
pq.top();  // 3
pq.pop();

// Min-heap
std::priority_queue<int, std::vector<int>, std::greater<int>> min_pq;
```

**`std::priority_queue`** — adaptor over `vector` + `heap` operations.

## Deque

`std::deque` — O(1) push/pop both ends; chunked storage — middle ground between vector and list.

## Applications

| Structure | Use |
|-----------|-----|
| Stack | DFS, undo, call stack, parsing |
| Queue | BFS, task scheduling, message buffers |
| Priority queue | Dijkstra, event simulation |

## Spark Engine in Practice

**FIFO job queue** — `GameWorldAssetLoader` uses `Array<PendingJob>` as a queue:

```cpp
pendingJobs.PushBack(job);           // enqueue (main thread)
job = pendingJobs[0];
pendingJobs.RemoveAt(0);             // dequeue (worker thread)
```

Completed results land in separate `Array<CompletedGltf>` buffers; `Pump()` on the main thread drains them — double-buffering between producer and consumer.

**Stack-like z-order** — UI hit-testing walks children back-to-front (topmost child first).

**Lightweight callbacks** — `UiVoidCallback` uses a function pointer + `void*` instead of `std::function` to avoid heap allocation on hot UI paths.

## Chapter Summary

- **Stack** — `vector` + `back`; `std::stack` adaptor
- **Queue** — `deque`; `std::queue` adaptor
- **Priority queue** — binary heap via `std::priority_queue`
- **Ring buffer** — fixed-size zero-allocation queue

**Next:** [Trees](04-trees.md)
