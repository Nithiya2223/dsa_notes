# Queues — Advanced Topics & Extras

## 🚀 Advanced Patterns

### 1. Multi-Source BFS
Seed the queue with **all** sources at once (distance 0), then BFS. Solves Rotting Oranges, Walls
and Gates, 01 Matrix — every cell gets its distance to the *nearest* source in one O(V+E) pass.
```javascript
const queue = [];
for (const src of allSources) { queue.push(src); visited.add(src); }
let dist = 0;
while (queue.length) {
  const size = queue.length;
  for (let i = 0; i < size; i++) { /* expand neighbors, push unvisited */ }
  dist++;
}
```

### 2. 0-1 BFS (deque)
When edge weights are only 0 or 1, a **deque** replaces Dijkstra: push 0-weight neighbors to the
**front**, 1-weight to the **back**. O(V+E) instead of O(E log V).

### 3. Monotonic Deque (window extrema)
Sliding Window Maximum/Minimum, "shortest subarray with sum ≥ k (with negatives)" — maintain
candidates in a deque (folder 24).

### 4. Two-stack queue & amortized analysis
The classic "queue from stacks": each element is moved between stacks at most once → amortized O(1).
A good place to *explain amortized analysis* out loud.

### 5. Priority queue (heap) vs plain queue
When order should be by **priority**, not arrival, you need a heap (folder 16). Dijkstra, Task
Scheduler simulation, and merge-k-lists use priority queues, not FIFO queues.

### 6. Circular buffer / ring for bounded streams
Fixed-memory queues for rate limiting, recent-window stats, and producer/consumer buffers.

---

## 🧠 Edge Cases to Always Check

- **Empty queue dequeue** → return sentinel / guard.
- **`Array.shift()` performance** — replace with an index pointer for large inputs.
- **BFS without `visited`** → infinite loop on cycles.
- **Marking visited at enqueue vs dequeue** — enqueue, to avoid duplicates in the queue.
- **Level boundaries** — snapshot `queue.length` before the level loop.
- **Circular buffer full vs empty** ambiguity — track a `count` to disambiguate.
- **Window expiry** in time-window counters — use `<` vs `<=` correctly for inclusive/exclusive windows.

---

## 🔗 Hybrid Problems

1. **Rotting Oranges / Walls and Gates** = Queue + Multi-source BFS (folder 18).
2. **Sliding Window Maximum** = Queue (deque) + Sliding Window (folders 06, 24).
3. **Task Scheduler** = Queue/Heap + Greedy (folders 16, 20).
4. **Course Schedule (topo sort)** = Queue (Kahn's algorithm) + Graph (folder 18).
5. **Implement Queue using Stacks** = Queue + Stacks + amortized analysis (folder 09).

---

## 🎯 Google / Meta / Amazon Specific Patterns

- **Google:** Sliding Window Maximum (deque), Hit Counter, multi-source BFS on grids — expects O(n)/O(V+E) and clean window/level logic.
- **Meta:** BFS level-order on trees/graphs, Task Scheduler, First Unique — fast and correct.
- **Amazon:** Design Circular Queue, Implement Queue using Stacks, BFS pathfinding — design + traversal, edge-case heavy.

---

## ⏱️ Time Management in Interviews

- **Clarify (1 min):** is order arrival-based (queue) or priority-based (heap)? bounded capacity? are revisits possible (need visited)?
- **Pick the tool:** nearest-first/levels → BFS queue; window extrema → deque; arrival-order events → FIFO; priority → heap.
- **Flag the `shift()` trap out loud:** "I'll use an index pointer instead of `shift()` so dequeue stays O(1)."
- **Test:** empty, single element, full circular buffer, cyclic graph (visited).

---

## 📝 Template to Memorize

**BFS level-order (the queue workhorse):**
```javascript
const queue = [start];
const visited = new Set([start]);
let level = 0;
while (queue.length) {
  const size = queue.length;            // snapshot this level
  for (let i = 0; i < size; i++) {
    const node = queue.shift();         // (index pointer for O(1) in hot paths)
    for (const nxt of neighbors(node)) {
      if (!visited.has(nxt)) { visited.add(nxt); queue.push(nxt); }
    }
  }
  level++;
}
```

---

## 🔄 Similar Topics — How to Distinguish

| Situation | Queue? | Use instead | Why |
|-----------|--------|-------------|-----|
| nearest-first / shortest unweighted path / levels | ✅ **BFS queue** | DFS/stack | FIFO explores by distance |
| explore deep / all paths / backtracking | ❌ | **stack / recursion** | LIFO/DFS fits |
| order by **priority**, not arrival | ❌ | **heap (priority queue)** | FIFO ignores priority |
| max/min within a sliding window | ✅ **deque** | plain queue | need both-end access |
| weighted shortest path (non-neg) | ❌ | **Dijkstra (heap)** | BFS only works unweighted (or 0-1 BFS) |

> Rule: **arrival-order / nearest-first → FIFO queue (BFS); window extrema → deque; priority order → heap; deep exploration → stack/DFS.**

➡️ Next module: [11 · Recursion & Backtracking](../11-recursion-and-backtracking/01-concepts-and-patterns.md)
