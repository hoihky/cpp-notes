# Chapter: Graphs

A **graph** G = (V, E) — vertices and edges. Model networks, dependencies, maps, and social graphs.

## Representations

### Adjacency List

```cpp
using Graph = std::vector<std::vector<int>>;  // weighted: vector<pair<int,int>>

Graph g(5);  // 5 vertices
g[0].push_back(1);
g[0].push_back(2);
g[1].push_back(3);
```

| | Adjacency list | Adjacency matrix |
|---|----------------|------------------|
| Space | O(V + E) | O(V²) |
| Edge query | O(degree) | O(1) |
| Best for | Sparse graphs | Dense graphs |

### Edge List

```cpp
struct Edge { int from, to, weight; };
std::vector<Edge> edges;
```

Useful for Kruskal's MST (sort edges).

## Breadth-First Search (BFS)

Shortest path in **unweighted** graphs:

```cpp
#include <queue>

std::vector<int> bfs(const Graph& g, int start) {
    int n = g.size();
    std::vector<int> dist(n, -1);
    std::queue<int> q;
    dist[start] = 0;
    q.push(start);

    while (!q.empty()) {
        int u = q.front();
        q.pop();
        for (int v : g[u]) {
            if (dist[v] == -1) {
                dist[v] = dist[u] + 1;
                q.push(v);
            }
        }
    }
    return dist;
}
```

## Depth-First Search (DFS)

```cpp
void dfs(const Graph& g, int u, std::vector<bool>& visited) {
    visited[u] = true;
    for (int v : g[u]) {
        if (!visited[v])
            dfs(g, v, visited);
    }
}

bool has_cycle_directed(const Graph& g, int u,
    std::vector<int>& state) {  // 0 unvisited, 1 visiting, 2 done
    state[u] = 1;
    for (int v : g[u]) {
        if (state[v] == 1) return true;
        if (state[v] == 0 && has_cycle_directed(g, v, state)) return true;
    }
    state[u] = 2;
    return false;
}
```

Applications: topological sort, connected components, cycle detection.

## Dijkstra's Algorithm (Weighted)

```cpp
#include <queue>

using P = std::pair<int, int>;  // dist, vertex
std::vector<int> dijkstra(const Graph& g, int start) {
    const int INF = 1e9;
    int n = g.size();
    std::vector<int> dist(n, INF);
    dist[start] = 0;
    std::priority_queue<P, std::vector<P>, std::greater<P>> pq;
    pq.push({0, start});

    while (!pq.empty()) {
        auto [d, u] = pq.top();
        pq.pop();
        if (d > dist[u]) continue;
        for (auto [v, w] : g[u]) {
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
        }
    }
    return dist;
}
```

Requires non-negative edge weights.

## Topological Sort

DAG ordering — dependencies, build systems:

```cpp
std::vector<int> topo_sort(const Graph& g) {
    int n = g.size();
    std::vector<int> indegree(n);
    for (int u = 0; u < n; ++u)
        for (int v : g[u]) ++indegree[v];

    std::queue<int> q;
    for (int i = 0; i < n; ++i)
        if (indegree[i] == 0) q.push(i);

    std::vector<int> order;
    while (!q.empty()) {
        int u = q.front();
        q.pop();
        order.push_back(u);
        for (int v : g[u])
            if (--indegree[v] == 0) q.push(v);
    }
    return order.size() == n ? order : std::vector<int>{};  // empty if cycle
}
```

## Union-Find (Disjoint Set)

Kruskal's MST, connectivity:

```cpp
class UnionFind {
    std::vector<int> parent_, rank_;
public:
    explicit UnionFind(int n) : parent_(n), rank_(n, 0) {
        std::iota(parent_.begin(), parent_.end(), 0);
    }
    int find(int x) {
        if (parent_[x] != x) parent_[x] = find(parent_[x]);
        return parent_[x];
    }
    bool unite(int a, int b) {
        a = find(a); b = find(b);
        if (a == b) return false;
        if (rank_[a] < rank_[b]) std::swap(a, b);
        parent_[b] = a;
        if (rank_[a] == rank_[b]) ++rank_[a];
        return true;
    }
};
```

## Spark Engine in Practice

**Scene tree** — `GameObject` parent/child links form a directed tree; `SetParent` rejects cycles.

**Grid adjacency** — `Connect3Demo` treats the board as a graph of adjacent cells for swap and match detection.

**Traversal** — `GameWorld::ForEachGameObject` visits all entities; `SparkTreeView::VisitNode` DFS-walks UI nodes.

**Update ordering** — `std::stable_sort` on component `UpdatePriority()` is a per-entity topological ordering of dependencies.

Spark uses domain-specific graphs (scene tree, tile grid) rather than a generic `Graph` class.

## Chapter Summary

- **Adjacency list** — default for sparse graphs
- **BFS** — shortest unweighted paths; **DFS** — cycles, components
- **Dijkstra** — weighted shortest paths with `priority_queue`
- **Topo sort** — DAG dependencies; **union-find** — connectivity/MST

**Congratulations** — you have completed the Modern C++ tutorial core curriculum. Revisit [index](../index.md) for the full map.
