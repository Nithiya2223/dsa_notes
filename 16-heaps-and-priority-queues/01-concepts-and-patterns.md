# Heaps & Priority Queues — Concepts & Patterns

## 🧭 What is a Heap?

A **heap** is a complete binary tree that maintains the **heap property**: in a **min-heap**, every
parent is ≤ its children (the **minimum is always at the root**); in a **max-heap**, every parent is ≥
its children (the **max at the root**). A **priority queue** is the abstract "always give me the
highest-priority item" interface — a heap is its standard implementation.

The superpower: **peek the min/max in O(1)**, and **insert/extract in O(log n)** — without keeping the
whole collection sorted.

> ⚠️ JavaScript has **no built-in heap**. You implement one (shown below) or simulate with sorted
> inserts. Knowing the implementation cold is itself a common interview ask.

---

## 🖥️ How it works in memory

A heap is stored as a **flat array** (not nodes/pointers). For a node at index `i`:
- left child = `2i + 1`, right child = `2i + 2`, parent = `(i - 1) / 2` (floored).

```
min-heap:          array representation (index in []):
        1                [1, 3, 6, 5, 9, 8]
       / \                0  1  2  3  4  5
      3   6
     / \   \             node i=1 (val 3): children at 3 (val 5) and 4 (val 9); parent at 0 (val 1)
    5   9   8

insert → put at end, "bubble up" while smaller than parent.   (O(log n) — height of a complete tree)
extract-min → take root, move last element to root, "sink down". (O(log n))
```

**Why O(log n):** the tree is *complete*, so its height is `⌊log₂ n⌋`. Bubble-up and sink-down each
travel at most one root-to-leaf path. The array layout gives O(1) parent/child math and great cache
locality (no pointer chasing). **Building** a heap from n items is **O(n)** (not O(n log n)) via
bottom-up heapify — a nice fact to know.

---

## ⚙️ Core Operations & Complexity

| Operation | Time | Space | Why |
|-----------|------|-------|-----|
| Peek min/max | O(1) | O(1) | It's the root (index 0) |
| Insert (push) | O(log n) | O(1) | Append + bubble up |
| Extract min/max (pop) | O(log n) | O(1) | Swap root with last, sink down |
| Build heap (heapify n) | O(n) | O(1) | Bottom-up sift |
| Search arbitrary | O(n) | O(1) | No ordering across siblings |
| Heap sort | O(n log n) | O(1) | n extracts |
| Top-K (size-k heap) | O(n log k) | O(k) | n pushes/pops on a k-heap |

---

## 🍎 Analogy

A heap is a **hospital triage queue**. Patients aren't served first-come-first-served; the most
critical (highest priority) is always seen next, instantly identifiable at the "front." When a new
patient arrives or one is treated, the queue quickly re-settles so the next-most-critical bubbles to
the front — you never fully sort all patients, you just keep the top one correct.

---

## 🔍 Pattern Recognition — When to Use This

### Trigger words & phrases
- "**kth largest / smallest**" → a size-k heap.
- "**top k** / **k most frequent** / **k closest**" → heap of size k.
- "**median** of a stream" → **two heaps** (max-heap + min-heap).
- "**merge k sorted** lists/arrays" → min-heap of heads.
- "**scheduling** / always pick the largest/smallest remaining" → priority queue.
- "**Dijkstra / Prim**" shortest path / MST → min-heap of edges (folder 18).
- "running min/max while inserting" → heap.

### Problem shape signals
- You repeatedly need the **extremum** of a changing set (not the full order).
- "k" is much smaller than n → keep only a size-k heap for O(n log k).
- Streaming data where you can't sort everything.

### Decision flowchart
```mermaid
flowchart TD
    A[Problem] --> B{Need kth / top-k / k-closest?}
    B -->|Yes| C[Size-k heap: min-heap for k LARGEST, max-heap for k SMALLEST]
    B -->|No| D{Streaming median?}
    D -->|Yes| E[Two heaps: max-heap (low half) + min-heap (high half)]
    D -->|No| F{Merge k sorted sequences?}
    F -->|Yes| G[Min-heap of current heads]
    F -->|No| H{Repeatedly pick max/min remaining?}
    H -->|Yes| I[Priority queue / greedy]
    A --> J{Shortest path with weights?}
    J -->|Yes| K[Dijkstra: min-heap (folder 18)]
```

> Counter-intuitive but key: for the **k largest**, use a **min-heap of size k** (evict the smallest);
> for the **k smallest**, use a **max-heap of size k** (evict the largest).

---

## 🧩 Core Patterns in This Topic

### 1. Size-K Heap (top-k / kth)
- **When:** kth largest, top k frequent, k closest points.
- **Idea:** keep a heap of exactly k; push, and if size > k pop the worst → O(n log k).

### 2. Two Heaps (running median / balance)
- **When:** median of a data stream, "IPO," "find median in a window."
- **Idea:** a max-heap for the lower half, a min-heap for the upper half, kept balanced.

### 3. K-Way Merge
- **When:** merge k sorted lists/arrays, smallest range covering k lists.
- **Idea:** min-heap holds one candidate per list; pop the smallest, push its successor.

### 4. Greedy with a Priority Queue
- **When:** task scheduler, reorganize string, connect ropes (min cost).
- **Idea:** always process the current most-frequent/cheapest item.

### 5. Heap in Graph Algorithms
- **When:** Dijkstra (shortest path), Prim (MST) — min-heap of frontier (folder 18).

---

## 🔧 JavaScript Implementation (a generic binary heap)

```javascript
// Min-heap by default; pass a comparator for custom/max behavior.
class Heap {
  constructor(compare = (a, b) => a - b) {  // a should come out first if compare(a,b) < 0
    this.data = [];
    this.compare = compare;
  }
  size() { return this.data.length; }
  peek() { return this.data[0]; }

  push(val) {
    this.data.push(val);
    this._bubbleUp(this.data.length - 1);
  }

  pop() {
    const top = this.data[0];
    const last = this.data.pop();
    if (this.data.length) { this.data[0] = last; this._sinkDown(0); }
    return top;
  }

  _bubbleUp(i) {
    while (i > 0) {
      const parent = (i - 1) >> 1;
      if (this.compare(this.data[i], this.data[parent]) >= 0) break; // in order → stop
      [this.data[i], this.data[parent]] = [this.data[parent], this.data[i]];
      i = parent;
    }
  }

  _sinkDown(i) {
    const n = this.data.length;
    while (true) {
      let smallest = i;
      const l = 2 * i + 1, r = 2 * i + 2;
      if (l < n && this.compare(this.data[l], this.data[smallest]) < 0) smallest = l;
      if (r < n && this.compare(this.data[r], this.data[smallest]) < 0) smallest = r;
      if (smallest === i) break;
      [this.data[i], this.data[smallest]] = [this.data[smallest], this.data[i]];
      i = smallest;
    }
  }
}

// Usage:
const minHeap = new Heap((a, b) => a - b);          // smallest first
const maxHeap = new Heap((a, b) => b - a);          // largest first
const byDist  = new Heap((a, b) => a.dist - b.dist); // custom objects
```

---

## ⚠️ Common Mistakes & Pitfalls

1. **Wrong heap type for top-k.** k *largest* → **min-heap** of size k (you evict the smallest). Using
   a max-heap of size k is wrong. (And vice versa for k smallest.)

2. **Using `array.sort()` repeatedly** to "maintain order." That's O(n log n) per insert — use a heap
   (O(log n) per insert) for streaming.

3. **Comparator sign errors.** `(a,b)=>a-b` is a min-heap; `(b-a)` is a max-heap. Getting the sign
   backward inverts everything.

4. **Forgetting JS has no built-in heap.** Don't assume `PriorityQueue` exists; implement or inline one.

5. **Not balancing the two heaps** (median): after each insert, rebalance so sizes differ by ≤ 1.

6. **Heap doesn't support fast arbitrary search/delete** — it's O(n). If you need decrease-key
   (Dijkstra), either use lazy deletion or a more advanced structure.

---

## 🔗 How This Connects to Other Topics

- **HashMaps** — frequency map + heap = Top K Frequent (folder 04).
- **Linked Lists** — Merge K Sorted Lists via a min-heap (folder 08).
- **Graphs** — Dijkstra/Prim use a min-heap (folder 18).
- **Sorting** — heap sort; quickselect is the heap-free alternative for kth (folder 13).
- **Greedy** — priority queues drive many greedy algorithms (folder 20).
- **Trees** — a heap is a complete binary tree (folder 14).

---

## 📚 Prerequisites

- [Trees — Concepts](../14-trees/01-concepts-and-patterns.md) — complete binary tree structure.
- [Arrays](../02-arrays/01-concepts-and-patterns.md) — heaps live in an array.
- [Sorting](../13-sorting/01-concepts-and-patterns.md) — for top-k / quickselect comparison.

➡️ Practice: [02 · Interview Questions](./02-interview-questions.md)
