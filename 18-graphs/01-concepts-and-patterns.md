# Graphs — Concepts & Patterns

## 🧭 What is a Graph?

A **graph** is a set of **vertices (nodes)** connected by **edges**. Unlike a tree, a graph can have
**cycles**, **disconnected components**, and **multiple paths** between nodes. Graphs model anything
relational: maps/roads, social networks, dependencies, the web, grids. Most "hard" interview problems
are graph problems in disguise (a 2D grid is a graph where each cell connects to its neighbors).

Edges can be **directed** (one-way) or **undirected**, **weighted** or **unweighted**.

```javascript
// Adjacency list (the usual interview representation)
const graph = {
  A: ['B', 'C'],
  B: ['D'],
  C: ['D'],
  D: []
};       // A → B, A → C, B → D, C → D  (directed)
```

---

## 🖥️ How it works in memory

Two representations dominate:

```
Adjacency LIST (Map: node → neighbors) — preferred, space O(V + E):
  A: [B, C]
  B: [D]
  C: [D]
  D: []

Adjacency MATRIX (V×V boolean/weight grid) — space O(V²):
      A  B  C  D
   A [0  1  1  0]
   B [0  0  0  1]
   C [0  0  0  1]
   D [0  0  0  0]
```

- **Adjacency list:** O(V + E) space; iterating a node's neighbors is O(degree). Best for **sparse**
  graphs (most real graphs). This is what you almost always use in interviews.
- **Adjacency matrix:** O(V²) space; edge lookup `hasEdge(u,v)` is O(1). Best for **dense** graphs or
  when you query edges frequently.

**Why traversal is O(V + E):** you visit each vertex once (V) and each edge once (E) while scanning
neighbor lists. A `visited` set prevents revisiting (essential — graphs have cycles, unlike trees).

---

## ⚙️ Core Operations & Complexity

| Operation | Time | Space | Why |
|-----------|------|-------|-----|
| BFS / DFS traversal | O(V + E) | O(V) | Visit each vertex+edge once; visited set/queue/stack |
| Build adjacency list | O(V + E) | O(V + E) | One pass over edges |
| Detect cycle (undirected) | O(V + E) | O(V) | DFS / Union-Find |
| Detect cycle (directed) | O(V + E) | O(V) | DFS colors / Kahn's |
| Topological sort | O(V + E) | O(V) | Kahn's (BFS) or DFS finish order |
| Shortest path (unweighted) | O(V + E) | O(V) | BFS by levels |
| Dijkstra (non-neg weights) | O((V+E) log V) | O(V) | Min-heap frontier |
| Union-Find op (path compression + rank) | ~O(α(V)) | O(V) | Near-constant amortized |

---

## 🍎 Analogy

A graph is a **city map**: intersections are vertices, roads are edges (one-way = directed). **BFS**
is the ripple from dropping a stone in a pond — it reaches everything one "ring" (distance) at a time,
so it finds the **fewest-roads route**. **DFS** is exploring a maze by always going deeper down one
corridor until you hit a dead end, then backing up. **Topological sort** is figuring out the order to
take courses when some require prerequisites.

---

## 🔍 Pattern Recognition — When to Use This

### Trigger words & phrases
- "**grid / matrix / islands / regions / cells**" → graph DFS/BFS (cells are nodes).
- "**connected components / groups / provinces**" → DFS/BFS or Union-Find.
- "**shortest path** / fewest steps" (unweighted) → **BFS**.
- "**shortest path** with weights (non-negative)" → **Dijkstra**.
- "**prerequisites / ordering / dependencies / build order**" → **topological sort**.
- "**can finish / cycle in dependencies**" → cycle detection (directed).
- "**spreading / rotting / flood fill**" → BFS (often multi-source).
- "**redundant connection / union / merge groups**" → **Union-Find**.

### Problem shape signals
- Entities with relationships; you traverse connections.
- A 2D grid where you move between adjacent cells.
- Dependencies/ordering → DAG + topo sort.

### Decision flowchart
```mermaid
flowchart TD
    A[Graph problem] --> B{Shortest path / fewest steps?}
    B -->|Unweighted| C[BFS by levels]
    B -->|Weighted, non-negative| D[Dijkstra: min-heap]
    B -->|No| E{Ordering with dependencies / cycle in directed graph?}
    E -->|Yes| F[Topological sort (Kahn's / DFS)]
    E -->|No| G{Connectivity / components / merge groups?}
    G -->|Static traversal| H[DFS or BFS + visited]
    G -->|Dynamic unions / cycle in undirected| I[Union-Find]
    A --> J{Explore all / flood fill / count regions?}
    J -->|Yes| K[DFS or BFS from each unvisited node]
```

---

## 🧩 Core Patterns in This Topic

### 1. DFS (recursive or stack)
- **When:** explore everything, count components, flood fill, path existence, cycle detection.
```javascript
function dfs(node, graph, visited) {
  if (visited.has(node)) return;
  visited.add(node);
  for (const next of graph[node]) dfs(next, graph, visited);
}
```

### 2. BFS (queue, level by level)
- **When:** shortest path in unweighted graphs, level/distance, multi-source spread.
```javascript
function bfs(start, graph) {
  const q = [start], visited = new Set([start]);
  let dist = 0;
  while (q.length) {
    const size = q.length;
    for (let i = 0; i < size; i++) {
      const node = q.shift();
      for (const next of graph[node]) if (!visited.has(next)) { visited.add(next); q.push(next); }
    }
    dist++;
  }
  return dist;
}
```

### 3. Grid Traversal (implicit graph)
- **When:** islands, rotting oranges, flood fill. Neighbors are the 4 (or 8) adjacent cells.

### 4. Topological Sort (DAG ordering)
- **When:** course schedule, build order, alien dictionary. Kahn's (in-degree BFS) or DFS finish order.

### 5. Union-Find (Disjoint Set Union)
- **When:** connectivity, count components with dynamic unions, detect cycle in undirected, redundant connection.

### 6. Dijkstra / Weighted Shortest Path
- **When:** non-negative weighted shortest path (network delay, cheapest flights). Min-heap frontier.

---

## 🔧 JavaScript Implementation (templates)

```javascript
// --- Build adjacency list from edges ---
function buildGraph(n, edges, directed = false) {
  const adj = Array.from({ length: n }, () => []);
  for (const [u, v] of edges) {
    adj[u].push(v);
    if (!directed) adj[v].push(u);
  }
  return adj;
}

// --- Grid DFS (count islands) ---
function numIslands(grid) {
  const m = grid.length, n = grid[0].length;
  let count = 0;
  const dfs = (r, c) => {
    if (r < 0 || c < 0 || r >= m || c >= n || grid[r][c] !== '1') return;
    grid[r][c] = '0';                    // mark visited (sink the land)
    dfs(r+1,c); dfs(r-1,c); dfs(r,c+1); dfs(r,c-1);
  };
  for (let r = 0; r < m; r++)
    for (let c = 0; c < n; c++)
      if (grid[r][c] === '1') { count++; dfs(r, c); }
  return count;
}

// --- Topological sort (Kahn's algorithm) ---
function topoSort(n, edges) {           // edges: [from, to]
  const adj = Array.from({ length: n }, () => []);
  const indeg = new Array(n).fill(0);
  for (const [u, v] of edges) { adj[u].push(v); indeg[v]++; }
  const q = [];
  for (let i = 0; i < n; i++) if (indeg[i] === 0) q.push(i);
  const order = [];
  while (q.length) {
    const node = q.shift();
    order.push(node);
    for (const next of adj[node]) if (--indeg[next] === 0) q.push(next);
  }
  return order.length === n ? order : []; // empty → cycle exists
}

// --- Union-Find (path compression + union by rank) ---
class UnionFind {
  constructor(n) { this.parent = [...Array(n).keys()]; this.rank = new Array(n).fill(0); }
  find(x) {                              // path compression
    while (this.parent[x] !== x) { this.parent[x] = this.parent[this.parent[x]]; x = this.parent[x]; }
    return x;
  }
  union(a, b) {                          // union by rank; returns false if already connected (cycle)
    let ra = this.find(a), rb = this.find(b);
    if (ra === rb) return false;
    if (this.rank[ra] < this.rank[rb]) [ra, rb] = [rb, ra];
    this.parent[rb] = ra;
    if (this.rank[ra] === this.rank[rb]) this.rank[ra]++;
    return true;
  }
}
```

---

## ⚠️ Common Mistakes & Pitfalls

1. **No `visited` set** → infinite loops on cycles, exponential revisits. Always track visited (mark
   on **enqueue** for BFS).

2. **Using DFS for shortest path in unweighted graphs.** DFS finds *a* path, not the shortest. Use BFS
   for fewest steps.

3. **Using BFS/Dijkstra with negative weights.** Dijkstra breaks on negative edges → use Bellman-Ford.

4. **Recursion depth on large grids/graphs** → stack overflow. Use iterative BFS/DFS for big inputs.

5. **Topological sort on a graph with a cycle.** If the output length < V, there's a cycle (no valid
   ordering) — handle it.

6. **Off-by-one / bounds in grid neighbors.** Check `0 ≤ r < m` and `0 ≤ c < n` before accessing.

7. **Directed vs undirected confusion.** Add both directions for undirected; one for directed.

---

## 🔗 How This Connects to Other Topics

- **Queues** — BFS engine; Kahn's topo sort (folder 10).
- **Stacks / Recursion** — DFS (folders 09, 11).
- **Heaps** — Dijkstra/Prim frontier (folder 16).
- **Union-Find** — connectivity; also used in Kruskal's MST.
- **Trees** — a tree is an acyclic connected graph (folder 14).
- **DP** — DP on DAGs (longest path, counting paths) (folder 19).

---

## 📚 Prerequisites

- [Queues](../10-queues/01-concepts-and-patterns.md) and [Stacks](../09-stacks/01-concepts-and-patterns.md).
- [Trees](../14-trees/01-concepts-and-patterns.md) — DFS/BFS generalize from trees.
- [Heaps](../16-heaps-and-priority-queues/01-concepts-and-patterns.md) — for Dijkstra.

➡️ Practice: [02 · Interview Questions](./02-interview-questions.md)
