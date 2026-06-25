# 🧭 Pattern Recognition Guide ⭐

> **The single most useful file in this repo.** Given *any* problem, this routes you to the right
> technique. Read a problem, scan the signals here, name the pattern in under a minute. Bookmark it.

The meta-process: **constraints tell you the complexity → the ask tells you the technique.** Combine
the [complexity-from-input table](./complexity-cheatsheet.md) with the routing below.

---

## 🌳 Master Decision Tree

```mermaid
flowchart TD
    START[Read the problem] --> INPUT{What is the input?}

    INPUT -->|Array / String| ARR{What's asked?}
    INPUT -->|Tree| TREE{Level-order or subtree-based?}
    INPUT -->|Graph / Grid| GRAPH{Path, connectivity, or ordering?}
    INPUT -->|Linked List| LL[Fast/slow, reverse, dummy head]
    INPUT -->|Intervals| INT[Sort by start/end + sweep]
    INPUT -->|Numbers / bits| NUM{Digits, primes, XOR, powers?}

    ARR -->|Contiguous subarray/substring| SUB{Non-negative aggregate?}
    SUB -->|Yes| SW[Sliding Window]
    SUB -->|No / exact sum with negatives| PS[Prefix Sum + HashMap]
    ARR -->|Pair/triple with sum, sorted| TP[Two Pointers]
    ARR -->|'Have I seen X' / counts / dedup| HM[HashMap / HashSet]
    ARR -->|Sorted + search/boundary| BS[Binary Search]
    ARR -->|Next greater/smaller| MS[Monotonic Stack]
    ARR -->|Top-k / kth / median| HEAP[Heap]
    ARR -->|All subsets/permutations| BT[Backtracking]
    ARR -->|Optimize/count w/ overlap| DP[Dynamic Programming]
    ARR -->|Safe local choice| GR[Greedy]

    TREE -->|Level/nearest| BFS[BFS]
    TREE -->|Subtree-dependent| DFS[DFS recursion]
    TREE -->|Sorted/kth in BST| INORDER[In-order traversal]

    GRAPH -->|Shortest unweighted| BFS2[BFS]
    GRAPH -->|Shortest weighted| DIJ[Dijkstra heap]
    GRAPH -->|Ordering/cycle in DAG| TOPO[Topological Sort]
    GRAPH -->|Connectivity/merge| UF[Union-Find / DFS]

    NUM -->|XOR / pairs cancel| XOR[Bit Manipulation]
    NUM -->|Formula / primes / powers| MATH[Math & Number Theory]
    NUM -->|Prefix / autocomplete words| TRIE[Trie]
```

---

## 📋 Signal → Technique → Example (50+ signals)

| # | Signal in the problem statement | Technique | Example problem |
|---|----------------------------------|-----------|-----------------|
| 1 | "two numbers that add to target" (unsorted) | HashMap (complement) | Two Sum |
| 2 | "two numbers add to target" (sorted) | Two Pointers | Two Sum II |
| 3 | "triplet / quadruplet summing to X" | Sort + Two Pointers | 3Sum, 4Sum |
| 4 | "contiguous subarray with sum/length condition" (non-neg) | Sliding Window | Min Size Subarray Sum |
| 5 | "subarray sum equals k" (negatives possible) | Prefix Sum + HashMap | Subarray Sum Equals K |
| 6 | "longest substring without repeating / k distinct" | Sliding Window + map | Longest Substring… |
| 7 | "maximum/minimum subarray sum" | Kadane's (DP) | Maximum Subarray |
| 8 | "product of array except self" | Prefix/Suffix products | Product Except Self |
| 9 | "have I seen this / duplicate / count of" | HashMap / HashSet | Contains Duplicate |
| 10 | "group by anagram / category" | HashMap canonical key | Group Anagrams |
| 11 | "top k / k most frequent / k closest" | Heap (size k) or bucket | Top K Frequent |
| 12 | "kth largest/smallest" | Heap or Quickselect | Kth Largest Element |
| 13 | "running median / median of stream" | Two Heaps | Find Median from Stream |
| 14 | "merge k sorted lists/arrays" | Min-Heap (k-way merge) | Merge K Sorted Lists |
| 15 | "next greater/smaller element" | Monotonic Stack | Daily Temperatures |
| 16 | "largest rectangle / span bounded by smaller" | Monotonic Stack | Largest Rectangle |
| 17 | "max/min in each sliding window of size k" | Monotonic Deque | Sliding Window Maximum |
| 18 | "sorted array, find/first/last position" | Binary Search | Search for a Range |
| 19 | "minimize the maximum / smallest x s.t. f(x)" | Binary Search on answer | Koko, Split Array |
| 20 | "rotated sorted array" | Modified Binary Search | Search in Rotated Array |
| 21 | "palindrome (string)" | Two Pointers / Expand center | Valid Palindrome, LPS |
| 22 | "anagram / same characters" | Frequency count | Valid Anagram |
| 23 | "prefix / autocomplete / dictionary of words" | Trie | Implement Trie, Word Search II |
| 24 | "maximize XOR of two numbers" | Binary Trie | Maximum XOR |
| 25 | "all subsets / power set" | Backtracking (start index) | Subsets |
| 26 | "all permutations / orderings" | Backtracking (used[]) | Permutations |
| 27 | "all combinations summing to target" | Backtracking | Combination Sum |
| 28 | "place items with constraints (board)" | Backtracking | N-Queens, Sudoku |
| 29 | "word/path exists in a grid" | DFS backtracking | Word Search |
| 30 | "number of ways / count configurations" (overlap) | DP (counting) | Decode Ways, Coin Change II |
| 31 | "min/max cost or length" (overlap) | DP (optimization) | Coin Change, Edit Distance |
| 32 | "can you reach / partition / make sum" | DP (boolean) | Partition Equal Subset Sum |
| 33 | "longest common / increasing subsequence" | Sequence DP | LCS, LIS |
| 34 | "take or skip each item under a budget" | Knapsack DP | 0/1 Knapsack, Target Sum |
| 35 | "optimal order to combine a range" | Interval DP | Burst Balloons |
| 36 | "wildcard / regex matching" | 2D String DP | Regex Matching |
| 37 | "buy/sell stock with states" | State-machine DP | Stock with Cooldown |
| 38 | "safe local choice → global optimum" | Greedy | Jump Game, Gas Station |
| 39 | "max non-overlapping / min removals" | Greedy (sort by end) | Non-overlapping Intervals |
| 40 | "merge overlapping intervals" | Sort by start + sweep | Merge Intervals |
| 41 | "minimum rooms / max concurrent" | Heap of ends / sweep | Meeting Rooms II |
| 42 | "shortest path, unweighted / fewest steps" | BFS | Word Ladder, Rotting Oranges |
| 43 | "shortest path, weighted non-negative" | Dijkstra (heap) | Network Delay Time |
| 44 | "prerequisites / build order / cycle in deps" | Topological Sort | Course Schedule |
| 45 | "connected components / merge groups / redundant edge" | Union-Find | Number of Components |
| 46 | "islands / regions / flood fill in a grid" | DFS/BFS on grid | Number of Islands |
| 47 | "spreading from multiple sources" | Multi-source BFS | Rotting Oranges, Walls/Gates |
| 48 | "linked list: cycle / middle / nth from end" | Fast & Slow pointers | Linked List Cycle |
| 49 | "reverse list / sublist / in groups" | Pointer reversal | Reverse Linked List |
| 50 | "O(1) get/put cache with eviction" | HashMap + Doubly Linked List | LRU Cache |
| 51 | "balanced parentheses / nesting / undo" | Stack | Valid Parentheses |
| 52 | "evaluate expression / decode nested" | Stack of contexts | Basic Calculator |
| 53 | "single number / pairs cancel" | XOR | Single Number |
| 54 | "count set bits / power of two" | Bit tricks | Number of 1 Bits |
| 55 | "huge exponent / x^n / mod" | Fast Exponentiation | Pow(x, n) |
| 56 | "primes up to n / factorization" | Sieve / trial division | Count Primes |
| 57 | "subset state of ≤ 20 items" | Bitmask (DP) | Partition to K Subsets |
| 58 | "answer mod 1e9+7 / overflow" | Modular arithmetic / BigInt | (many counting DPs) |

---

## 🔀 When Two Patterns Both Seem to Fit — How to Decide

| Conflict | Choose… | Because |
|----------|---------|---------|
| **Sliding Window vs Prefix Sum** | Window if values are **non-negative** & contiguous; Prefix+map if **negatives** / exact-sum counting | Window needs a monotonic aggregate |
| **Two Pointers vs Sliding Window** | Two pointers for **pairs in sorted** data; window for **contiguous subarray** conditions | Different problem shapes |
| **Two Pointers vs HashMap** (pair sum) | Two pointers if **sorted** (O(1) space); HashMap if **unsorted** (avoid the sort) | Space vs sort cost |
| **Binary Search vs Two Pointers** (sorted) | Binary search to **find a value/boundary**; two pointers for a **pair/area** | Single target vs relationship |
| **Backtracking vs DP** | Backtracking to **list all** solutions; DP to **count / optimize** with overlap | Enumeration vs aggregation |
| **Greedy vs DP** | Greedy if a **provably safe** local choice exists; DP if choices **interact** | Counterexample-check greedy first |
| **BFS vs DFS** (graph) | BFS for **shortest/levels**; DFS for **explore-all / path-exists** | Distance vs reachability |
| **BFS vs Dijkstra** | BFS if **unweighted**; Dijkstra if **weighted non-negative** | Weights need priority |
| **Heap vs Quickselect** (kth) | Heap for **streaming / top-k**; quickselect for **one-shot kth** (O(n) avg) | Streaming vs batch |
| **Heap vs Monotonic Deque** (window) | Deque for **window max/min** (O(n)); heap for **arbitrary priority** | Position-bounded vs not |
| **Union-Find vs DFS** (components) | Union-Find for **dynamic unions / online**; DFS for a **static** graph | Incremental vs one-pass |
| **Sort-by-start vs Sort-by-end** (intervals) | Start to **merge**; End for **greedy selection/removal** | Different invariants |
| **Memoization vs Tabulation** (DP) | Top-down to **derive quickly**; bottom-up to **avoid recursion / optimize space** | Same complexity, different ergonomics |
| **Recursion vs Iteration** | Recursion for **hierarchical/branching**; iteration for **linear/deep** (avoid overflow) | Clarity vs stack safety |
| **String DP vs Greedy** (matching) | DP when local choices **interact** (regex); greedy only if provably safe | Matching usually needs DP |

---

## ⚡ 60-Second Triage Checklist

1. **What's the input type?** (array/string, tree, graph/grid, linked list, intervals, numbers)
2. **What's the constraint on n?** → target complexity (n ≤ 20 → exponential ok; 10⁵ → O(n log n); 10⁶ → O(n)).
3. **What's the verb?** find / count / optimize / validate / generate-all / shortest.
4. **Match the signal** in the table above → name the technique.
5. **Two fit?** Use the conflict table.
6. **State brute force, then the leverage point** (hashmap? sort? window? heap? memo?).

> If you can do steps 1–4 out loud in under a minute, you've already shown the interviewer the most
> important skill: **pattern recognition.**

Related: [Complexity Cheatsheet](./complexity-cheatsheet.md) · [JS DSA Tricks](./javascript-dsa-tricks.md) · [Interview Strategy](./interview-strategy.md)
