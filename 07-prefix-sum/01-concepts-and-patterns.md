# Prefix Sum — Concepts & Patterns

## 🧭 What is Prefix Sum?

A **prefix sum** array stores cumulative totals: `prefix[i]` = sum of the first `i` elements. Once
built, the sum of **any range** `[i, j]` is a single subtraction: `prefix[j+1] - prefix[i]` — O(1)
per query instead of O(n). It's the canonical **precompute-once, answer-many** technique, and paired
with a hashmap it solves a whole class of "subarray sum" problems that sliding windows can't (when
negatives are present).

```javascript
const nums = [3, 1, 4, 1, 5];
const prefix = [0, 3, 4, 8, 9, 14];   // prefix[i] = sum of first i elements
// sum of nums[1..3] = prefix[4] - prefix[1] = 9 - 3 = 6   (1+4+1)
```

---

## 🖥️ How it works in memory

A second array of length `n+1` holds running totals. The extra leading `0` (`prefix[0]=0`) lets the
range formula work uniformly without special-casing index 0.

```
 nums:        [ 3 , 1 , 4 , 1 , 5 ]
 index:         0   1   2   3   4
 prefix:    [0,  3,  4,  8,  9, 14]
 index:      0   1   2   3   4   5

 range sum nums[i..j] = prefix[j+1] - prefix[i]
                                  ^subtract everything before i

 e.g. nums[2..4] = prefix[5] - prefix[2] = 14 - 4 = 10  (4+1+5) ✅
```

**Why O(1) queries:** the subtraction cancels out the shared prefix, leaving exactly the range sum.
Building the array is one O(n) pass; each query is then O(1). The cost is **O(n) extra space**.

---

## ⚙️ Core Operations & Complexity

| Operation | Time | Space | Why |
|-----------|------|-------|-----|
| Build prefix array | O(n) | O(n) | One cumulative pass |
| Range sum query | O(1) | O(1) | One subtraction |
| Update an element (immutable prefix) | O(n) | — | Must rebuild suffix; use a Fenwick/Segment tree for fast updates |
| 2D prefix build | O(m·n) | O(m·n) | Inclusion–exclusion grid |
| 2D range query | O(1) | O(1) | 4-term inclusion–exclusion |
| Prefix + hashmap (subarray = k) | O(n) | O(n) | One pass, map of seen prefixes |

---

## 🍎 Analogy

Prefix sums are like **mile markers on a highway**. Each marker shows total distance from the start.
To find the distance between exit 12 and exit 30, you don't re-drive the road — you just subtract the
two markers (30's mileage − 12's mileage). Building the markers takes one drive (O(n)); every
distance question afterward is instant (O(1)).

---

## 🔍 Pattern Recognition — When to Use This

### Trigger words & phrases
- "**range sum** query" / "sum between indices i and j" (especially **many** queries) → prefix sum.
- "subarray sum **equals k**" (with possible **negatives**) → prefix sum + hashmap.
- "subarray sum **divisible by k**" → prefix `% k` + hashmap.
- "contiguous array with equal number of 0s and 1s" → map 0→−1, prefix sum + hashmap.
- "**2D** region sum" / "submatrix sum" → 2D prefix sum.
- "running sum" / "cumulative" → literally prefix sum.

### Problem shape signals
- You need **repeated range aggregates** over a static array.
- A subarray-sum problem has **negative numbers**, so sliding window's monotonic assumption fails.
- You want to convert "sum of a range" into "difference of two precomputed values."

### Decision flowchart
```mermaid
flowchart TD
    A[Subarray / range sum problem] --> B{Many range-sum queries on a static array?}
    B -->|Yes| C{1D or 2D?}
    C -->|1D| D[1D prefix array → O(1) queries]
    C -->|2D| E[2D prefix grid → inclusion-exclusion]
    B -->|No| F{Find/count subarrays with sum == k?}
    F -->|All non-negative| G[Sliding Window also works]
    F -->|Negatives present| H[Prefix Sum + HashMap]
    F -->|Divisible by k| I[Prefix % k + HashMap]
    A --> J{Frequent element updates?}
    J -->|Yes| K[Fenwick / Segment Tree instead]
```

---

## 🧩 Core Patterns in This Topic

### 1. 1D Prefix Array (range sum queries)
- **When:** repeated `sum(i..j)` on a static array.
- **Template:**
  ```javascript
  const prefix = [0];
  for (let i = 0; i < nums.length; i++) prefix[i + 1] = prefix[i] + nums[i];
  const rangeSum = (i, j) => prefix[j + 1] - prefix[i]; // inclusive
  ```

### 2. Prefix Sum + HashMap (count/length of subarray sum == k)
- **When:** "how many subarrays sum to k," with negatives.
- **Key idea:** a subarray `(i..j)` sums to k iff `prefix[j+1] - prefix[i] = k`, i.e. `prefix[i] = prefix[j+1] - k`. Count earlier prefixes equal to `current - k`.
- **Template:**
  ```javascript
  const seen = new Map([[0, 1]]);   // prefix 0 seen once
  let prefix = 0, count = 0;
  for (const x of nums) {
    prefix += x;
    count += seen.get(prefix - k) || 0;
    seen.set(prefix, (seen.get(prefix) || 0) + 1);
  }
  ```

### 3. Prefix Modulo (divisible by k)
- **When:** "subarray sum divisible by k." Two prefixes with the same remainder bound a divisible subarray.
- **Template:** key the map by `((prefix % k) + k) % k`.

### 4. Difference Array (range updates)
- **When:** apply many "add v to range [l, r]" updates, then read the final array.
- **Template:** `diff[l] += v; diff[r+1] -= v;` then prefix-sum `diff` to materialize.
  ```javascript
  const diff = new Array(n + 1).fill(0);
  for (const [l, r, v] of updates) { diff[l] += v; diff[r + 1] -= v; }
  const arr = []; let run = 0;
  for (let i = 0; i < n; i++) { run += diff[i]; arr[i] = run; }
  ```

### 5. 2D Prefix Sum (submatrix sums)
- **When:** repeated rectangle-sum queries.
- See implementation below.

### 6. Prefix Products / Suffix combos
- **When:** "product except self" (folder 02) — prefix and suffix products.

---

## 🔧 JavaScript Implementation

```javascript
// --- 1D immutable range-sum (LeetCode 303) ---
class NumArray {
  constructor(nums) {
    this.prefix = [0];
    for (let i = 0; i < nums.length; i++)
      this.prefix[i + 1] = this.prefix[i] + nums[i];
  }
  sumRange(i, j) {                 // inclusive [i, j]
    return this.prefix[j + 1] - this.prefix[i];
  }
}

// --- 2D prefix sum (LeetCode 304) ---
class NumMatrix {
  constructor(matrix) {
    const m = matrix.length, n = matrix[0].length;
    // pre[i+1][j+1] = sum of submatrix from (0,0) to (i,j)
    this.pre = Array.from({ length: m + 1 }, () => new Array(n + 1).fill(0));
    for (let i = 0; i < m; i++)
      for (let j = 0; j < n; j++)
        this.pre[i + 1][j + 1] =
          matrix[i][j] + this.pre[i][j + 1] + this.pre[i + 1][j] - this.pre[i][j];
  }
  sumRegion(r1, c1, r2, c2) {      // inclusion-exclusion of 4 corners
    const p = this.pre;
    return p[r2 + 1][c2 + 1] - p[r1][c2 + 1] - p[r2 + 1][c1] + p[r1][c1];
  }
}
```

The 2D inclusion–exclusion picture:
```
sumRegion = BIG - TOP - LEFT + TOPLEFT
  (TOPLEFT added back because it was subtracted twice)

  +---------------------+
  |        TOP          |
  |     +----------+    |
  | LEFT|  region  |    |
  |     +----------+    |
  +---------------------+
```

---

## ⚠️ Common Mistakes & Pitfalls

1. **Off-by-one in the range formula.** With a leading `0`, inclusive `sum(i..j) = prefix[j+1] - prefix[i]`. Mixing 0/1-indexing here is the #1 bug.

2. **Forgetting the seeded `{0: 1}`** in the hashmap variant — it accounts for subarrays starting at index 0. Without it you miss valid answers.

3. **Using sliding window when negatives exist.** Window logic assumes growing the window grows the sum; negatives break that. Use prefix + map.

4. **Negative modulo for the divisible-by-k variant.** In JS, `-1 % 5 = -1`. Normalize with `((x % k) + k) % k`.

5. **Rebuilding prefix after every update.** Prefix arrays are for **static** data. If elements change frequently, use a **Fenwick (BIT) or segment tree**.

6. **2D corner index slips.** Double-check which corners are subtracted; draw the rectangle.

---

## 🔗 How This Connects to Other Topics

- **HashMaps** — the partner for subarray-sum counting (folder 04).
- **Sliding Window** — the alternative for non-negative subarray sums (folder 06).
- **Arrays** — Product Except Self uses prefix/suffix products (folder 02).
- **Trees** — "Path Sum III" applies prefix-sum-on-a-path during DFS (folder 14).
- **Segment Trees / Fenwick** — generalize prefix sums to support fast updates (advanced).

---

## 📚 Prerequisites

- [Arrays — Concepts](../02-arrays/01-concepts-and-patterns.md).
- [HashMaps & Sets](../04-hashmaps-and-sets/01-concepts-and-patterns.md) — for the count-subarrays pattern.
- [Sliding Window](../06-sliding-window/01-concepts-and-patterns.md) — to know when to use which.

➡️ Practice: [02 · Interview Questions](./02-interview-questions.md)
