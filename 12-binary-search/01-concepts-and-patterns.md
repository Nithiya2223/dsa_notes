# Binary Search — Concepts & Patterns

## 🧭 What is Binary Search?

**Binary search** finds a target in a **sorted** search space by repeatedly **halving** it: compare
the middle, then discard the half that can't contain the answer. Each step throws away 50% of the
candidates, giving **O(log n)** — for a million elements, ~20 comparisons.

The deeper idea: binary search works on **any monotonic predicate** — not just sorted arrays. If you
can phrase the problem as "find the boundary where a yes/no condition flips," you can binary search,
even over an *answer space* (e.g., "smallest speed that works").

```javascript
function binarySearch(arr, target) {
  let lo = 0, hi = arr.length - 1;
  while (lo <= hi) {
    const mid = lo + ((hi - lo) >> 1);  // avoid overflow; midpoint
    if (arr[mid] === target) return mid;
    if (arr[mid] < target) lo = mid + 1; // target in right half
    else hi = mid - 1;                   // target in left half
  }
  return -1;
}
```

---

## 🖥️ How it works in memory

Binary search needs **O(1) random access** (jump to any index instantly) — which arrays provide and
linked lists do not. It reads `arr[mid]` directly and adjusts two index variables. No extra
structure → **O(1) space**.

```
sorted: [2, 5, 8, 12, 16, 23, 38, 56, 72, 91]  target = 23
 indices 0  1  2  3   4   5   6   7   8   9

step 1: lo=0 hi=9 mid=4 arr[4]=16 <23 -> lo=5
step 2: lo=5 hi=9 mid=7 arr[7]=56 >23 -> hi=6
step 3: lo=5 hi=6 mid=5 arr[5]=23 == target -> return 5

Search space: 10 -> 5 -> 2 -> 1   (halves each step) -> log2(10) ≈ 3.3 steps
```

**Why it requires sorted/monotonic data:** the decision "go left or right" depends on the half being
ordered so that one side is guaranteed to (not) contain the answer. On unsorted data, neither half
can be safely discarded.

---

## ⚙️ Core Operations & Complexity

| Operation | Time | Space | Why |
|-----------|------|-------|-----|
| Search (found/not) | O(log n) | O(1) | Halve the range each step |
| Lower bound (first ≥ x) | O(log n) | O(1) | Boundary variant |
| Upper bound (first > x) | O(log n) | O(1) | Boundary variant |
| Binary search on answer | O(log(range)·check) | O(1) | Halve the numeric answer space |
| Search in rotated array | O(log n) | O(1) | One half is always sorted |
| 2D matrix search | O(log(m·n)) | O(1) | Treat as a flat sorted array |

---

## 🍎 Analogy

Binary search is **looking up a word in a dictionary**. You don't read page by page — you flip to
the middle, see if your word comes before or after, and discard half the book. Repeat. A 1000-page
dictionary is found in ~10 flips. The "phone book guessing game" (I'm thinking of a number 1–100,
higher/lower?) is the same: each guess halves the range.

---

## 🔍 Pattern Recognition — When to Use This

### Trigger words & phrases
- "**sorted** array" + find/search → binary search.
- "find **first/last** position of…" → lower/upper bound.
- "**minimize the maximum** / maximize the minimum" → binary search on the answer.
- "smallest/largest value such that **f(x) is true**" (monotonic) → binary search on answer.
- "**rotated** sorted array" → modified binary search.
- "in O(**log n**)" stated explicitly → almost always binary search.
- "search a **2D sorted** matrix" → treat as flattened sorted array.

### Problem shape signals
- The data is sorted, or you can define a **monotonic** yes/no predicate over a range.
- A linear O(n) scan is "too slow" given a large bound and the answer has structure.

### Decision flowchart
```mermaid
flowchart TD
    A[Search/optimization problem] --> B{Sorted array or matrix?}
    B -->|Yes| C{Exact target or boundary?}
    C -->|Exact| D[Classic binary search]
    C -->|First/last/insert position| E[Lower / Upper bound]
    B -->|Rotated sorted| F[Modified binary search: identify sorted half]
    B -->|No explicit array| G{Can you define a monotonic predicate f(x)?}
    G -->|Yes| H[Binary search on the ANSWER space]
    G -->|No| Z[Binary search probably doesn't apply]
```

---

## 🧩 Core Patterns in This Topic

### 1. Classic Search (`lo <= hi`)
- **When:** find exact value in sorted array.
- **Template:** shown above.

### 2. Lower Bound / Upper Bound (`lo < hi`)
- **When:** first index `≥ x` (lower) or first `> x` (upper); insertion point; count occurrences.
- **Template:**
  ```javascript
  // first index where arr[i] >= x
  function lowerBound(arr, x) {
    let lo = 0, hi = arr.length;          // hi is exclusive
    while (lo < hi) {
      const mid = lo + ((hi - lo) >> 1);
      if (arr[mid] < x) lo = mid + 1; else hi = mid;
    }
    return lo;
  }
  ```

### 3. Binary Search on the Answer
- **When:** "minimize the max / maximize the min," "smallest k such that condition holds."
- **Template:** define `feasible(x)` (monotonic), binary search the smallest feasible `x`.
  ```javascript
  let lo = minAns, hi = maxAns;
  while (lo < hi) {
    const mid = lo + ((hi - lo) >> 1);
    if (feasible(mid)) hi = mid; else lo = mid + 1;
  }
  return lo; // smallest feasible
  ```

### 4. Rotated Array Search
- **When:** sorted then rotated; one half is always sorted — check which, then narrow.

### 5. Search in 2D Matrix
- **When:** rows and columns sorted; flatten index `mid → [row, col]`.

### 6. Find Peak / Boundary by Comparison to Neighbor
- **When:** "find a peak element"; compare `mid` to `mid+1` to decide direction.

---

## 🔧 JavaScript Implementation (the canonical templates)

```javascript
// --- Classic: exact match ---
function search(arr, target) {
  let lo = 0, hi = arr.length - 1;
  while (lo <= hi) {
    const mid = lo + ((hi - lo) >> 1);
    if (arr[mid] === target) return mid;
    if (arr[mid] < target) lo = mid + 1;
    else hi = mid - 1;
  }
  return -1;
}

// --- Lower bound: first index with arr[i] >= target ---
function lowerBound(arr, target) {
  let lo = 0, hi = arr.length;             // exclusive upper
  while (lo < hi) {
    const mid = lo + ((hi - lo) >> 1);
    if (arr[mid] < target) lo = mid + 1;
    else hi = mid;
  }
  return lo;
}

// --- Binary search on the answer (smallest x with feasible(x) true) ---
function searchAnswer(lo, hi, feasible) {
  while (lo < hi) {
    const mid = lo + Math.floor((hi - lo) / 2);
    if (feasible(mid)) hi = mid;           // mid works → try smaller
    else lo = mid + 1;                     // mid fails → need bigger
  }
  return lo;
}
```

---

## ⚠️ Common Mistakes & Pitfalls

1. **Integer midpoint pitfalls.** Use `lo + ((hi - lo) >> 1)` (or `Math.floor((lo+hi)/2)`). In other
   languages `(lo+hi)/2` overflows; in JS it can also bias rounding for huge numbers — the
   `lo + (hi-lo)/2` form is the safe habit.

2. **Infinite loop from a non-shrinking range.** With `lo < hi` and `lo = mid` (not `mid+1`), `mid`
   can stay equal to `lo` forever. Match your boundary updates to your loop condition.

3. **Wrong `<=` vs `<`.** Classic exact search uses `lo <= hi` with `hi = mid-1`/`lo = mid+1`. Boundary
   (lower/upper bound) uses `lo < hi` with `hi = mid`. Mixing them causes off-by-one or loops.

4. **Forgetting the array must be sorted** (or the predicate monotonic). Binary search on unsorted
   data silently returns wrong answers.

5. **Off-by-one at boundaries** — returning `lo`, `lo-1`, or `mid` incorrectly. Trace tiny cases (0, 1, 2 elements).

6. **Not recognizing "binary search on the answer."** Many "minimize the maximum" problems look like
   they need DP/greedy but are a clean binary search over a numeric range.

---

## 🔗 How This Connects to Other Topics

- **Sorting** — binary search needs sorted data; sort first if needed (folder 13).
- **Arrays** — rotated/2D search (folder 02).
- **Two Pointers** — alternative on sorted data (folder 05).
- **Greedy** — the `feasible(x)` check in "binary search on answer" is often a greedy simulation (folder 20).
- **Trees (BST)** — a BST *is* binary search on a tree (folder 15).

---

## 📚 Prerequisites

- [Time Complexity](../01-foundations/02-time-complexity.md) — why halving gives O(log n).
- [Arrays](../02-arrays/01-concepts-and-patterns.md) — O(1) random access requirement.
- [Sorting](../13-sorting/01-concepts-and-patterns.md).

➡️ Practice: [02 · Interview Questions](./02-interview-questions.md)
