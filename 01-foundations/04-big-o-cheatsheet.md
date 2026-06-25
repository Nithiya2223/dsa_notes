# Big-O Cheatsheet

> A scannable reference. Bookmark this. Every operation below is explained in detail in its topic folder — this is the lookup table.

---

## 📐 Complexity Hierarchy (best → worst)

```
FAST  O(1)  <  O(log n)  <  O(n)  <  O(n log n)  <  O(n^2)  <  O(n^3)  <  O(2^n)  <  O(n!)  SLOW

 O(1)        flat line               ____________________________
 O(log n)    barely rises            ___/
 O(n)        straight diagonal      /
 O(n log n)  slightly curved up    /
 O(n^2)      parabola             /
 O(2^n)      vertical wall       |
 O(n!)       worse than wall     |
```

**Rule of thumb for n at input size:** if `n` is small, even O(2ⁿ) is fine; if `n` is huge, you
need O(n) or O(log n). See the "what complexity should my solution be" table at the bottom.

---

## 🗃️ Data Structure Operations

> "Average" assumes good hashing / balanced trees. Worst case noted where it bites.

| Data Structure | Access | Search | Insert | Delete | Space | Notes |
|----------------|--------|--------|--------|--------|-------|-------|
| **Array (by index)** | O(1) | O(n) | O(n)* | O(n)* | O(n) | *end insert/delete O(1) amortized |
| **Dynamic Array (push/pop end)** | O(1) | O(n) | O(1) amort. | O(1) | O(n) | resize doubles capacity |
| **String** | O(1) | O(n) | O(n) | O(n) | O(n) | immutable in JS — edits make a new string |
| **Linked List (singly)** | O(n) | O(n) | O(1)† | O(1)† | O(n) | †if you hold the node/prev pointer |
| **Doubly Linked List** | O(n) | O(n) | O(1)† | O(1)† | O(n) | O(1) delete given the node |
| **Stack** | O(n) | O(n) | O(1) | O(1) | O(n) | push/pop the top |
| **Queue** | O(n) | O(n) | O(1) | O(1) | O(n) | enqueue/dequeue ends |
| **Deque** | O(1) ends | O(n) | O(1) ends | O(1) ends | O(n) | double-ended |
| **HashMap / HashSet** | — | O(1) avg / O(n) worst | O(1) avg | O(1) avg | O(n) | worst case = many collisions |
| **Balanced BST (e.g. red-black)** | O(log n) | O(log n) | O(log n) | O(log n) | O(n) | keeps keys sorted |
| **Binary Heap** | O(1) peek | O(n) | O(log n) | O(log n) | O(n) | min/max at root |
| **Trie** | — | O(L) | O(L) | O(L) | O(Σ·N) | L = key length, Σ = alphabet |
| **Union-Find (path comp + rank)** | — | ~O(α(n)) | — | — | O(n) | α = inverse Ackermann ≈ constant |

> JS specifics: `Map`/`Set` give average O(1) get/set/has/delete. `Array.includes`/`indexOf` are
> O(n). `Array.shift`/`unshift` are **O(n)** (they reindex) — avoid in hot loops; use a real
> queue or index pointer.

---

## ⚙️ Algorithm Complexities

| Algorithm | Time (avg) | Time (worst) | Space | Notes |
|-----------|-----------|--------------|-------|-------|
| Linear Search | O(n) | O(n) | O(1) | unsorted scan |
| Binary Search | O(log n) | O(log n) | O(1) | requires sorted input |
| Two Pointers (one pass) | O(n) | O(n) | O(1) | usually on sorted/paired data |
| Sliding Window | O(n) | O(n) | O(1)–O(k) | each element enters/exits once |
| Prefix Sum (build) | O(n) | O(n) | O(n) | then O(1) range queries |
| DFS / BFS (graph) | O(V + E) | O(V + E) | O(V) | V vertices, E edges |
| Dijkstra (binary heap) | O((V+E) log V) | — | O(V) | non-negative weights |
| Topological Sort (Kahn) | O(V + E) | O(V + E) | O(V) | DAGs only |
| Union-Find op | ~O(α(n)) | O(log n) | O(n) | near-constant amortized |
| Backtracking (subsets) | O(2ⁿ · n) | — | O(n) | n = items |
| Backtracking (permutations) | O(n! · n) | — | O(n) | |
| Recursion w/ memoization | O(states · work) | — | O(states) | DP transform |
| Knapsack DP | O(n·W) | O(n·W) | O(n·W)→O(W) | pseudo-polynomial |

---

## 🔀 Sorting Algorithms Comparison

| Algorithm | Best | Average | Worst | Space | Stable? | When used |
|-----------|------|---------|-------|-------|---------|-----------|
| **Bubble Sort** | O(n) | O(n²) | O(n²) | O(1) | ✅ | teaching only |
| **Selection Sort** | O(n²) | O(n²) | O(n²) | O(1) | ❌ | minimal swaps |
| **Insertion Sort** | O(n) | O(n²) | O(n²) | O(1) | ✅ | small/nearly-sorted data |
| **Merge Sort** | O(n log n) | O(n log n) | O(n log n) | O(n) | ✅ | guaranteed, linked lists, external sort |
| **Quick Sort** | O(n log n) | O(n log n) | O(n²) | O(log n) | ❌ | general-purpose, in-place |
| **Heap Sort** | O(n log n) | O(n log n) | O(n log n) | O(1) | ❌ | O(1) space guarantee |
| **Counting Sort** | O(n + k) | O(n + k) | O(n + k) | O(k) | ✅ | small integer range k |
| **Radix Sort** | O(d·(n+k)) | O(d·(n+k)) | O(d·(n+k)) | O(n + k) | ✅ | fixed-width integers/strings |
| **Bucket Sort** | O(n + k) | O(n + k) | O(n²) | O(n) | ✅ | uniformly distributed floats |

> **JavaScript's `Array.prototype.sort`**: V8 uses **TimSort** (a merge/insertion hybrid) →
> **O(n log n)**, **stable**. Remember to pass a comparator for numbers: `arr.sort((a,b)=>a-b)`,
> otherwise it sorts lexicographically as strings!

---

## 🧮 "What Complexity Should My Solution Be?" (from input size)

Interviewers leak the expected complexity through the constraints. Use this table to reverse-engineer it:

| Input size `n` | Feasible complexity | Likely technique |
|----------------|---------------------|------------------|
| n ≤ 10–12 | O(n!), O(2ⁿ) | permutations, brute-force backtracking |
| n ≤ 20–25 | O(2ⁿ) | subset enumeration, bitmask DP |
| n ≤ 100 | O(n³) | 3 nested loops, interval DP |
| n ≤ 1,000 | O(n²) | nested loops, simple DP |
| n ≤ 10⁵ | O(n log n) | sorting, heap, binary search, divide & conquer |
| n ≤ 10⁶ | O(n) or O(n log n) | single pass, two pointers, sliding window |
| n ≤ 10⁸ | O(n) with tiny constant, or O(log n) | math formula, binary search on answer |
| n > 10⁹ | O(log n) or O(1) | math, bit tricks, closed-form |

> Roughly, a modern machine does ~10⁸ simple operations per second in an interview-judge sense.
> If `n = 10⁵` and you propose O(n²) = 10¹⁰ operations, that's too slow — the constraint is telling
> you to find O(n log n).

---

## 📌 Quick Mental Triggers

| You see… | Think… |
|----------|--------|
| "sorted array" | binary search or two pointers → O(log n) / O(n) |
| "subarray / substring" | sliding window or prefix sum |
| "all combinations / subsets / permutations" | backtracking → exponential/factorial |
| "kth largest / smallest", "top k" | heap → O(n log k) |
| "shortest path (unweighted)" | BFS → O(V+E) |
| "shortest path (weighted, non-neg)" | Dijkstra → O((V+E) log V) |
| "prefix / autocomplete" | trie → O(L) |
| "overlapping subproblems" | DP / memoization |
| "can I reach / is it connected" | DFS/BFS or Union-Find |
| "max/min so far while scanning" | greedy or DP |

➡️ Next: [05 · Recursion & the Call Stack](./05-recursion-and-call-stack.md)
