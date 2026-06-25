# ⏱️ Complexity Cheatsheet

> Scannable lookup for every data structure and algorithm in this course, plus a guide for choosing
> your target complexity from the input size.

---

## 📐 Complexity Hierarchy

```
FAST  O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!)  SLOW
```

| Class | If n doubles, work… | Example |
|-------|---------------------|---------|
| O(1) | unchanged | hashmap lookup, array index |
| O(log n) | +constant | binary search |
| O(n) | doubles | single scan |
| O(n log n) | ~2.1× | sorting, heap operations over n |
| O(n²) | quadruples | nested loops |
| O(2ⁿ) | squares | subsets, naive recursion |
| O(n!) | explodes | permutations |

---

## 🗃️ Data Structure Operations

| Structure | Access | Search | Insert | Delete | Space | Notes |
|-----------|--------|--------|--------|--------|-------|-------|
| Array (index) | O(1) | O(n) | O(n)* | O(n)* | O(n) | *end: O(1) amortized |
| Dynamic Array (push/pop) | O(1) | O(n) | O(1)am | O(1) | O(n) | resize doubles |
| String (JS, immutable) | O(1) | O(n) | O(n) | O(n) | O(n) | edits copy |
| Singly Linked List | O(n) | O(n) | O(1)† | O(1)† | O(n) | †with node ptr |
| Doubly Linked List | O(n) | O(n) | O(1)† | O(1)† | O(n) | O(1) delete given node |
| Stack | O(n) | O(n) | O(1) | O(1) | O(n) | LIFO ends |
| Queue (proper) | O(n) | O(n) | O(1) | O(1) | O(n) | FIFO; avoid arr.shift() |
| Deque | O(1) ends | O(n) | O(1) ends | O(1) ends | O(n) | both ends |
| HashMap / HashSet | — | O(1)avg/O(n) | O(1)avg | O(1)avg | O(n) | worst = collisions |
| Balanced BST | O(log n) | O(log n) | O(log n) | O(log n) | O(n) | keeps sorted |
| Binary Heap | O(1) peek | O(n) | O(log n) | O(log n) | O(n) | min/max at root |
| Trie | — | O(L) | O(L) | O(L) | O(Σ·N·L) | L=key len |
| Union-Find | — | ~O(α(n)) | — | — | O(n) | α ≈ constant |
| Fenwick / Segment Tree | — | O(log n) | O(log n) | O(log n) | O(n) | range queries + updates |

> JS reminders: `Map`/`Set` get/set/has = O(1) avg; `Array.includes/indexOf` = O(n);
> `Array.shift/unshift` = **O(n)**; `Array.sort` = O(n log n) stable (TimSort).

---

## ⚙️ Algorithm Complexities

| Algorithm | Time (avg) | Time (worst) | Space | Notes |
|-----------|-----------|--------------|-------|-------|
| Linear Search | O(n) | O(n) | O(1) | unsorted |
| Binary Search | O(log n) | O(log n) | O(1) | sorted only |
| Two Pointers | O(n) | O(n) | O(1) | usually sorted |
| Sliding Window | O(n) | O(n) | O(1)–O(k) | each elem in/out once |
| Prefix Sum (build) | O(n) | O(n) | O(n) | O(1) range query |
| DFS / BFS (graph) | O(V+E) | O(V+E) | O(V) | adjacency list |
| Dijkstra (heap) | O((V+E)log V) | — | O(V) | non-neg weights |
| Bellman-Ford | O(V·E) | O(V·E) | O(V) | handles negatives |
| Topological Sort | O(V+E) | O(V+E) | O(V) | DAG only |
| Union-Find op | ~O(α(n)) | O(log n) | O(n) | path compression |
| Backtracking (subsets) | O(2ⁿ·n) | — | O(n) | |
| Backtracking (perms) | O(n!·n) | — | O(n) | |
| Memoized recursion / DP | O(states·work) | — | O(states) | |
| Knapsack DP | O(n·W) | O(n·W) | O(W)→O(n·W) | pseudo-polynomial |
| Kadane's | O(n) | O(n) | O(1) | max subarray |
| Quickselect (kth) | O(n) | O(n²) | O(1) | randomize pivot |
| Fast Exponentiation | O(log n) | O(log n) | O(1) | square-and-multiply |
| Sieve of Eratosthenes | O(n log log n) | — | O(n) | primes ≤ n |

---

## 🔀 Sorting Comparison

| Algorithm | Best | Average | Worst | Space | Stable | When |
|-----------|------|---------|-------|-------|--------|------|
| Bubble | O(n) | O(n²) | O(n²) | O(1) | ✅ | teaching |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | ❌ | min swaps |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | ✅ | small / nearly sorted |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) | ✅ | guaranteed, lists, stability |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) | ❌ | general in-place |
| Heap | O(n log n) | O(n log n) | O(n log n) | O(1) | ❌ | O(1) space guarantee |
| Counting | O(n+k) | O(n+k) | O(n+k) | O(k) | ✅ | small int range |
| Radix | O(d(n+k)) | O(d(n+k)) | O(d(n+k)) | O(n+k) | ✅ | fixed-width ints/strings |

> **JS `Array.sort`** = TimSort → O(n log n), stable. Always pass `(a,b)=>a-b` for numbers.

---

## 🎯 What Complexity Should My Solution Be? (from n)

| Input size n | Feasible complexity | Likely technique |
|--------------|---------------------|------------------|
| ≤ 10–12 | O(n!), O(2ⁿ) | permutations, brute backtracking |
| ≤ 20–25 | O(2ⁿ) | subset enumeration, bitmask DP |
| ≤ 100–500 | O(n³) | 3 nested loops, interval DP |
| ≤ 1,000–5,000 | O(n²) | nested loops, basic DP |
| ≤ 10⁵ | O(n log n) | sort, heap, binary search |
| ≤ 10⁶ | O(n) / O(n log n) | one pass, two pointers, window |
| ≤ 10⁸ | O(n) tiny const / O(log n) | math, binary search on answer |
| > 10⁹ | O(log n) / O(1) | formula, bit tricks |

> Rough rule: ~10⁸ simple ops/sec. If `n=10⁵` and you propose O(n²)=10¹⁰, that's too slow → the
> constraint is telling you to find O(n log n).

---

## 🧠 Quick Recall — "When I see…"

| You see… | Think… |
|----------|--------|
| sorted array | binary search / two pointers |
| contiguous subarray | sliding window / prefix sum / Kadane |
| top k / kth | heap / quickselect |
| next greater/smaller | monotonic stack |
| window max/min | monotonic deque |
| shortest unweighted path | BFS |
| weighted shortest path | Dijkstra |
| dependencies/order | topological sort |
| connected / merge | union-find |
| prefix / autocomplete | trie |
| overlapping subproblems | DP |
| all subsets/perms | backtracking |
| pairs cancel | XOR |

Related: [Pattern Recognition Guide](./pattern-recognition-guide.md) · [JS DSA Tricks](./javascript-dsa-tricks.md) · [Interview Strategy](./interview-strategy.md)
