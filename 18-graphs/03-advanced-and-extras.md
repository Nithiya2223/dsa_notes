# Graphs — Advanced Topics & Extras

## 🚀 Advanced Patterns

### 1. Dijkstra's Algorithm (weighted shortest path)
Non-negative weights, single source → min-heap frontier; pop the closest unsettled node, relax its
edges. O((V+E) log V). Powers Network Delay Time, Cheapest Flights (with a stop limit), Path With
Minimum Effort, Swim in Rising Water.
```javascript
function dijkstra(n, adj, src) {            // adj[u] = [[v, w], ...]
  const dist = new Array(n).fill(Infinity); dist[src] = 0;
  const heap = new Heap((a, b) => a[0] - b[0]); // [dist, node]
  heap.push([0, src]);
  while (heap.size()) {
    const [d, u] = heap.pop();
    if (d > dist[u]) continue;              // stale entry (lazy deletion)
    for (const [v, w] of adj[u]) if (d + w < dist[v]) { dist[v] = d + w; heap.push([dist[v], v]); }
  }
  return dist;
}
```

### 2. Topological Sort — two flavors
Kahn's (BFS, in-degree) and DFS finish-order (reverse post-order). Both detect cycles. Used for build
orders, schedules, alien dictionary, and DP on DAGs.

### 3. Union-Find with path compression + union by rank
Near-constant amortized operations. Connectivity, Kruskal's MST, redundant connection, accounts merge,
number of islands II (dynamic).

### 4. Minimum Spanning Tree (Kruskal / Prim)
Kruskal = sort edges + Union-Find; Prim = grow from a node with a min-heap. "Min Cost to Connect All
Points," "Connecting Cities With Minimum Cost."

### 5. Bellman-Ford / 0-1 BFS
Bellman-Ford handles **negative** weights and detects negative cycles (O(V·E)). 0-1 BFS (deque)
handles 0/1 weights in O(V+E).

### 6. Bidirectional BFS
Search from both ends and meet in the middle → roughly square-roots the frontier in Word Ladder-type
problems.

### 7. Cycle detection nuances
Undirected: Union-Find or DFS with parent tracking. Directed: DFS with 3 colors (white/gray/black) or
Kahn's (leftover nodes = cycle).

---

## 🧠 Edge Cases to Always Check

- **Disconnected graph** → loop over all nodes as potential DFS/BFS starts.
- **Self-loops and parallel edges**.
- **Empty graph / single node**.
- **Cycle present** → topo sort returns partial; handle the "impossible" case.
- **Directed vs undirected** — add one vs both directions.
- **Negative weights** → Dijkstra invalid; use Bellman-Ford.
- **Grid bounds** and **visited marking on enqueue** (BFS) to avoid duplicates.
- **Large graphs** → iterative DFS/BFS to avoid recursion overflow.

---

## 🔗 Hybrid Problems

1. **Dijkstra / Prim** = Graphs + Heaps (folder 16).
2. **Topological sort** = Graphs + Queue (Kahn's) / DFS (folders 10, 11).
3. **Number of Islands II** = Graphs + Union-Find (dynamic).
4. **Word Ladder** = Graphs + BFS + string transformations (folder 03).
5. **Alien Dictionary** = Graphs + Topo Sort + string comparison.
6. **Cheapest Flights Within K Stops** = Graphs + BFS/Bellman-Ford + state (stops).
7. **Course Schedule** = Graphs + cycle detection + DP-on-DAG variants.

---

## 🎯 Google / Meta / Amazon Specific Patterns

- **Google:** Dijkstra variants, Alien Dictionary, Swim in Rising Water, Word Ladder — weighted paths, topo sort, careful invariants.
- **Meta:** Number of Islands, Clone Graph, Course Schedule, Word Ladder, Graph Valid Tree — BFS/DFS + topo/union-find, fast.
- **Amazon:** grid BFS/DFS (islands, rotting oranges), Course Schedule, Word Ladder, Union-Find — extremely common; expect at least one.

---

## ⏱️ Time Management in Interviews

- **Clarify (1–2 min):** directed/undirected? weighted? can it have cycles/be disconnected? grid or explicit edges?
- **Pick the algorithm fast:** fewest steps → BFS; weighted → Dijkstra; ordering/cycle → topo sort; connectivity/merge → Union-Find; explore all → DFS.
- **State complexity as O(V+E)** and mention adjacency list.
- **Always mention `visited`** and marking on enqueue.
- **Test:** disconnected, single node, cycle, grid boundaries.

**Say out loud:** "This is unweighted shortest path, so BFS gives the answer in O(V+E); I'll mark nodes visited as I enqueue them to avoid duplicates."

---

## 📝 Template to Memorize

**BFS (shortest path) + DFS (explore) + Union-Find** — the three you must have cold:
```javascript
// BFS shortest path (unweighted)
const q = [start]; const visited = new Set([start]); let steps = 0;
while (q.length) {
  const size = q.length;
  for (let i = 0; i < size; i++) {
    const node = q.shift();
    if (node === target) return steps;
    for (const nb of neighbors(node)) if (!visited.has(nb)) { visited.add(nb); q.push(nb); }
  }
  steps++;
}

// Union-Find core
const find = (x) => { while (p[x] !== x) { p[x] = p[p[x]]; x = p[x]; } return x; };
const union = (a, b) => { const ra = find(a), rb = find(b); if (ra === rb) return false; p[ra] = rb; return true; };
```

---

## 🔄 Similar Topics — How to Distinguish

| Problem | Use | Not | Why |
|---------|-----|-----|-----|
| fewest steps / unweighted shortest path | **BFS** | DFS | BFS explores by distance |
| weighted shortest path, non-negative | **Dijkstra (heap)** | BFS | weights need priority |
| weighted with negatives | **Bellman-Ford** | Dijkstra | Dijkstra breaks on negatives |
| ordering with dependencies | **Topological sort** | plain DFS | need a valid linear order |
| dynamic connectivity / merge groups / undirected cycle | **Union-Find** | repeated DFS | near-constant unions |
| explore all / count regions / path exists | **DFS or BFS** | — | either works; DFS is simplest |
| min cost to connect all | **MST (Kruskal/Prim)** | shortest path | MST ≠ shortest path |

> Rule: **unweighted shortest → BFS; weighted → Dijkstra (Bellman-Ford if negatives); ordering/cycle in DAG → topo sort; connectivity/merging → Union-Find; min total connection cost → MST.**

➡️ Next module: [19 · Dynamic Programming](../19-dynamic-programming/01-concepts-and-patterns.md)
