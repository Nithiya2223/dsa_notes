# Sorting — Concepts & Patterns

## 🧭 What is Sorting?

**Sorting** arranges elements into a defined order (usually ascending). Beyond being a problem
itself, sorting is a **preprocessing superpower**: once data is sorted, two pointers, binary search,
greedy sweeps, and duplicate-grouping all become easy. Knowing *which* sort to use — and when to just
call the built-in — is the interview skill.

```javascript
const nums = [5, 2, 8, 1];
nums.sort((a, b) => a - b);  // ⚠️ ALWAYS pass a comparator for numbers!
// without it: [1, 2, 5, 8] only by luck — default sorts as STRINGS
[10, 2, 1].sort();           // → [1, 10, 2]  (lexicographic, a classic bug)
```

---

## 🖥️ How it works in memory

Comparison sorts rearrange elements by comparing pairs. **In-place** sorts (quicksort, heapsort) use
O(1)–O(log n) extra space by swapping within the array; **out-of-place** sorts (merge sort) allocate
O(n) scratch space to merge.

```
Merge sort (divide & conquer):           Quick sort (partition around pivot):
        [5 2 8 1]                            [5 2 8 1]  pivot=1
       /         \                           partition → [.. < 1 ..][1][.. > 1 ..]
   [5 2]        [8 1]                         recurse on each side, in place
   /  \         /  \
 [5] [2]      [8] [1]                         swaps happen within the same array → O(1) aux
   \  /         \  /
   [2 5]  +    [1 8]   <- merge needs O(n) scratch buffer
        \      /
       [1 2 5 8]
```

**Why O(n log n) is the floor for comparison sorts:** there are `n!` possible orderings; each
comparison gives one bit of information, so you need at least `log₂(n!) ≈ n log n` comparisons to
distinguish them. **Non-comparison sorts** (counting, radix) beat this by *not* comparing — they
bucket by value, achieving O(n + k) when the value range `k` is small.

---

## ⚙️ Core Operations & Complexity

| Algorithm | Best | Average | Worst | Space | Stable | Use when |
|-----------|------|---------|-------|-------|--------|----------|
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | ✅ | tiny / nearly sorted |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | ✅ | guaranteed bound, linked lists, stability |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | ❌ | general in-place, average-fast |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | ❌ | O(1) space guarantee |
| Counting Sort | O(n+k) | O(n+k) | O(n+k) | O(k) | ✅ | small integer range k |
| Radix Sort | O(d(n+k)) | O(d(n+k)) | O(d(n+k)) | O(n+k) | ✅ | fixed-width integers/strings |

> **JS built-in** `Array.prototype.sort` = **TimSort** (merge+insertion hybrid): O(n log n), **stable**.
> In interviews you usually *call* it and spend your time on the surrounding logic — but be ready to
> implement merge/quick sort if asked.

---

## 🍎 Analogy

Sorting is **organizing a hand of playing cards**. Most people do **insertion sort**: pick up cards
one at a time and slide each into its correct spot among the already-sorted cards — great for a small
hand (few cards), painful for a huge deck. For a huge deck you'd split it into piles, sort each, and
merge (merge sort). Counting sort is like having 13 labeled slots (A–K) and just dropping each card
into its slot — no comparing at all.

---

## 🔍 Pattern Recognition — When to Use This

### Trigger words & phrases
- "the array is/becomes **sorted**" enables → two pointers, binary search, greedy.
- "**merge** / **overlap** intervals" → sort by start, then sweep.
- "**kth largest/smallest**" → sort (or quickselect / heap).
- "**custom order**" (largest number, sort by frequency) → comparator.
- "values are small integers / bounded" → counting/radix sort (O(n)).
- "sort with O(1) space" → heap sort (or in-place quicksort).
- "nearly sorted / k-sorted" → insertion sort or a heap.

### Problem shape signals
- A problem is hard unsorted but trivial sorted → **sort first**, then apply another pattern.
- You need a **non-default ordering** → write a comparator.

### Decision flowchart
```mermaid
flowchart TD
    A[Need order / sorting helps?] --> B{Just need it sorted?}
    B -->|Small int range| C[Counting / Radix sort O(n+k)]
    B -->|General| D[Use built-in sort O(n log n)]
    B -->|O(1) space required| E[Heap sort]
    B -->|Stability required| F[Merge sort / built-in]
    A --> G{Sorting as a step for another pattern?}
    G -->|Pairs/triples| H[Sort → Two Pointers]
    G -->|Search/boundary| I[Sort → Binary Search]
    G -->|Intervals| J[Sort by start → sweep]
    G -->|Kth element| K[Quickselect O(n) avg / Heap]
```

---

## 🧩 Core Patterns in This Topic

### 1. Sort + Two Pointers / Binary Search
- **When:** pair/triple sums, closest pairs, dedup. Sorting unlocks O(n)/O(log n) follow-ups.

### 2. Sort by Custom Comparator
- **When:** "largest number," sort by frequency, sort intervals.
- **Template:** `arr.sort((a, b) => /* negative if a before b */)`.

### 3. Interval Sweep
- **When:** merge/insert intervals, meeting rooms. Sort by start, scan once (folder 23).

### 4. Counting / Bucket Sort
- **When:** bounded integer values; sort or "top k frequent" in O(n).

### 5. Quickselect (partial sort)
- **When:** kth largest/smallest without full sort → O(n) average.

### 6. Three-Way Partition (Dutch flag)
- **When:** sort 3 categories in place (folder 05).

---

## 🔧 JavaScript Implementation (merge sort + quicksort + quickselect)

```javascript
// --- Merge sort: stable, guaranteed O(n log n), O(n) space ---
function mergeSort(arr) {
  if (arr.length <= 1) return arr;
  const mid = arr.length >> 1;
  const left = mergeSort(arr.slice(0, mid));
  const right = mergeSort(arr.slice(mid));
  // merge two sorted halves
  const out = [];
  let i = 0, j = 0;
  while (i < left.length && j < right.length)
    out.push(left[i] <= right[j] ? left[i++] : right[j++]); // <= keeps it stable
  while (i < left.length) out.push(left[i++]);
  while (j < right.length) out.push(right[j++]);
  return out;
}

// --- Quick sort: in place, average O(n log n) ---
function quickSort(arr, lo = 0, hi = arr.length - 1) {
  if (lo >= hi) return arr;
  const p = partition(arr, lo, hi);
  quickSort(arr, lo, p - 1);
  quickSort(arr, p + 1, hi);
  return arr;
}
function partition(arr, lo, hi) {
  const pivot = arr[hi];           // (random pivot in practice to avoid O(n^2))
  let i = lo;
  for (let j = lo; j < hi; j++) {
    if (arr[j] < pivot) { [arr[i], arr[j]] = [arr[j], arr[i]]; i++; }
  }
  [arr[i], arr[hi]] = [arr[hi], arr[i]]; // pivot into place
  return i;
}

// --- Quickselect: kth smallest (0-indexed k) in O(n) average ---
function quickSelect(arr, k, lo = 0, hi = arr.length - 1) {
  if (lo === hi) return arr[lo];
  const p = partition(arr, lo, hi);
  if (p === k) return arr[p];
  return p < k ? quickSelect(arr, k, p + 1, hi) : quickSelect(arr, k, lo, p - 1);
}
```

---

## ⚠️ Common Mistakes & Pitfalls

1. **`sort()` without a comparator on numbers.** Default lexicographic order: `[1,10,2,21,3]`. Always
   `sort((a,b) => a-b)`.

2. **Comparator that doesn't return a number.** Returning a boolean (`a > b`) is undefined behavior;
   return `a - b` (or negative/zero/positive).

3. **Assuming quicksort is always O(n log n).** Worst case O(n²) on sorted input with a bad pivot —
   randomize the pivot or use median-of-three.

4. **Forgetting stability when it matters.** Sorting by a secondary key relies on a **stable** sort
   (JS `sort` is stable since ES2019).

5. **Mutating vs returning.** `Array.sort` sorts **in place** and returns the same array — surprising
   if you expected an untouched original. Copy first (`[...arr].sort(...)`) if needed.

6. **Using O(n log n) sort when O(n) counting sort fits** (small bounded values) — leaving performance on the table.

---

## 🔗 How This Connects to Other Topics

- **Two Pointers / Binary Search** — sorting is their enabler (folders 05, 12).
- **Intervals** — sort by start, then sweep (folder 23).
- **Heaps** — heap sort; top-k without full sort (folder 16).
- **Quickselect** — partial sorting for kth element.
- **Greedy** — many greedy algorithms sort first (folder 20).

---

## 📚 Prerequisites

- [Time/Space Complexity](../01-foundations/02-time-complexity.md) — to compare sorts.
- [Recursion](../01-foundations/05-recursion-and-call-stack.md) — merge/quick sort are recursive.
- [Two Pointers](../05-two-pointers/01-concepts-and-patterns.md), [Binary Search](../12-binary-search/01-concepts-and-patterns.md).

➡️ Practice: [02 · Interview Questions](./02-interview-questions.md)
