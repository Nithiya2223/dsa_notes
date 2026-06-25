# Binary Search — Interview Questions

## 📊 Problem Difficulty Map

| # | Problem | Difficulty | Companies | Pattern Used |
|---|---------|------------|-----------|--------------|
| 1 | Binary Search | Easy | Amazon, Meta | Classic |
| 2 | Search a 2D Matrix | Medium | Amazon, Microsoft | Flattened search |
| 3 | Koko Eating Bananas | Medium | Amazon, Google, Meta | Search on answer |
| 4 | Find Minimum in Rotated Sorted Array | Medium | Amazon, Microsoft | Rotated search |
| 5 | Search in Rotated Sorted Array | Medium | Amazon, Meta, Google | Rotated search |
| 6 | Time Based Key-Value Store | Medium | Amazon, Google | Upper bound |
| 7 | Median of Two Sorted Arrays | Hard | Amazon, Google, Adobe | Partition binary search |
| 8 | Find Peak Element | Medium | Amazon, Google | Neighbor comparison |
| 9 | Find First and Last Position (Search for a Range) | Medium | Amazon, Meta | Lower/upper bound |
| 10 | Split Array Largest Sum | Hard | Amazon, Google | Search on answer |

---

## Problems

---

### 1. Binary Search
**Difficulty:** Easy · **Asked at:** Amazon, Meta · **LeetCode #:** 704

#### 📋 Problem Statement
Return the index of `target` in a sorted array, or -1.

#### 🔍 Pattern Recognition
- "sorted + find" → **classic binary search**.

#### ⚡ Optimized Approach
**Complexity:** Time O(log n), Space O(1).
```javascript
function solveOptimal(nums, target) {
  let lo = 0, hi = nums.length - 1;
  while (lo <= hi) {
    const mid = lo + ((hi - lo) >> 1);
    if (nums[mid] === target) return mid;
    if (nums[mid] < target) lo = mid + 1;
    else hi = mid - 1;
  }
  return -1;
}
```

#### 🧪 Walkthrough
`[-1,0,3,5,9,12], target=9` → mid 3 (5<9) → lo 4 → mid 4 (9) → index **4**.

#### 🔁 Variations & Follow-ups
- Return insertion index when missing → lower bound (Search Insert Position, LC 35).

---

### 2. Search a 2D Matrix
**Difficulty:** Medium · **Asked at:** Amazon, Microsoft · **LeetCode #:** 74

#### 📋 Problem Statement
Each row sorted; first of each row > last of previous. Search `target`.

#### 🔍 Pattern Recognition
- "fully sorted when flattened" → **binary search treating the matrix as a 1D array**.

#### ⚡ Optimized Approach
**Complexity:** Time O(log(m·n)), Space O(1).
```javascript
function solveOptimal(matrix, target) {
  const m = matrix.length, n = matrix[0].length;
  let lo = 0, hi = m * n - 1;
  while (lo <= hi) {
    const mid = lo + ((hi - lo) >> 1);
    const val = matrix[Math.floor(mid / n)][mid % n]; // map flat index → 2D
    if (val === target) return true;
    if (val < target) lo = mid + 1; else hi = mid - 1;
  }
  return false;
}
```

#### 🧪 Walkthrough
mid index maps to `[mid/n][mid%n]`; otherwise identical to 1D search.

#### 🔁 Variations & Follow-ups
- Search a 2D Matrix II (LC 240): rows/cols sorted but not globally → staircase from top-right, O(m+n).

---

### 3. Koko Eating Bananas
**Difficulty:** Medium · **Asked at:** Amazon, Google, Meta · **LeetCode #:** 875

#### 📋 Problem Statement
Piles of bananas; eat at speed `k`/hour (one pile at a time). Minimum integer `k` to finish within `h` hours.

#### 🔍 Pattern Recognition
- "minimum speed such that it finishes in time" → **binary search on the answer** `k` (monotonic: faster = fewer hours).

#### 🐌 Brute Force
Try every `k` from 1 upward → O(max·n).

#### ⚡ Optimized Approach
**Complexity:** Time O(n·log(maxPile)), Space O(1).
```javascript
function solveOptimal(piles, h) {
  const hoursNeeded = (k) => piles.reduce((sum, p) => sum + Math.ceil(p / k), 0);
  let lo = 1, hi = Math.max(...piles);
  while (lo < hi) {
    const mid = lo + ((hi - lo) >> 1);
    if (hoursNeeded(mid) <= h) hi = mid;   // fast enough → try slower
    else lo = mid + 1;                     // too slow → go faster
  }
  return lo;
}
```

#### 🧪 Walkthrough
`piles=[3,6,7,11], h=8` → answer **4** (smallest speed finishing in ≤8 hours).

#### 🔁 Variations & Follow-ups
- Same shape as Capacity to Ship Packages (LC 1011), Minimum Days to Make Bouquets (LC 1482).

---

### 4. Find Minimum in Rotated Sorted Array
**Difficulty:** Medium · **Asked at:** Amazon, Microsoft · **LeetCode #:** 153

#### 📋 Problem Statement
Find the min in a rotated sorted array of distinct values, O(log n).

#### 🔍 Pattern Recognition
- "rotated sorted, O(log n)" → modified binary search comparing `mid` to `hi`.

#### ⚡ Optimized Approach
**Complexity:** Time O(log n), Space O(1).
```javascript
function solveOptimal(nums) {
  let lo = 0, hi = nums.length - 1;
  while (lo < hi) {
    const mid = lo + ((hi - lo) >> 1);
    if (nums[mid] > nums[hi]) lo = mid + 1; // min in right half
    else hi = mid;                          // min at mid or left
  }
  return nums[lo];
}
```

#### 🧪 Walkthrough
`[4,5,6,7,0,1,2]` → converges to index 4 → **0**.

#### 🔁 Variations & Follow-ups
- With duplicates (LC 154): `nums[mid]===nums[hi]` → `hi--` (worst case O(n)).

---

### 5. Search in Rotated Sorted Array
**Difficulty:** Medium · **Asked at:** Amazon, Meta, Google · **LeetCode #:** 33

#### 📋 Problem Statement
Find `target` in a rotated sorted array of distinct ints, O(log n).

#### 🔍 Pattern Recognition
- "rotated sorted search" → one half is sorted; test if target lies in it.

#### ⚡ Optimized Approach
**Complexity:** Time O(log n), Space O(1).
```javascript
function solveOptimal(nums, target) {
  let lo = 0, hi = nums.length - 1;
  while (lo <= hi) {
    const mid = lo + ((hi - lo) >> 1);
    if (nums[mid] === target) return mid;
    if (nums[lo] <= nums[mid]) {                 // left sorted
      if (nums[lo] <= target && target < nums[mid]) hi = mid - 1; else lo = mid + 1;
    } else {                                     // right sorted
      if (nums[mid] < target && target <= nums[hi]) lo = mid + 1; else hi = mid - 1;
    }
  }
  return -1;
}
```

#### 🧪 Walkthrough
`[4,5,6,7,0,1,2], target=0` → left half sorted, 0 not in it → search right → found at 4.

#### 🔁 Variations & Follow-ups
- Duplicates (LC 81) can degrade to O(n).

---

### 6. Time Based Key-Value Store
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 981

#### 📋 Problem Statement
`set(key, value, timestamp)`; `get(key, timestamp)` returns the value with the largest timestamp ≤ the query.

#### 🔍 Pattern Recognition
- "largest timestamp ≤ t" on increasing timestamps → **binary search (upper bound − 1)**.

#### ⚡ Optimized Approach
**Complexity:** set O(1), get O(log n), Space O(n).
```javascript
class TimeMap {
  constructor() { this.map = new Map(); } // key -> [[ts, val], ...] increasing ts
  set(key, value, timestamp) {
    if (!this.map.has(key)) this.map.set(key, []);
    this.map.get(key).push([timestamp, value]);
  }
  get(key, timestamp) {
    const arr = this.map.get(key);
    if (!arr) return "";
    let lo = 0, hi = arr.length - 1, res = "";
    while (lo <= hi) {
      const mid = lo + ((hi - lo) >> 1);
      if (arr[mid][0] <= timestamp) { res = arr[mid][1]; lo = mid + 1; } // candidate, look right
      else hi = mid - 1;
    }
    return res;
  }
}
```

#### 🧪 Walkthrough
set("a","x",1), set("a","y",4); get("a",3)→"x"; get("a",5)→"y".

#### 🔁 Variations & Follow-ups
- Timestamps are strictly increasing per the problem, so no sort needed.

---

### 7. Median of Two Sorted Arrays
**Difficulty:** Hard · **Asked at:** Amazon, Google, Adobe · **LeetCode #:** 4

#### 📋 Problem Statement
Median of two sorted arrays in O(log(m+n)).

#### 🔍 Pattern Recognition
- "median of two sorted, log time" → **binary search the partition** of the smaller array.

#### ⚡ Optimized Approach
**Key Insight:** find a split so that left halves of both arrays contain the first half of all elements, with `maxLeft ≤ minRight`.
**Complexity:** Time O(log(min(m,n))), Space O(1).
```javascript
function solveOptimal(a, b) {
  if (a.length > b.length) [a, b] = [b, a]; // binary search the shorter
  const m = a.length, n = b.length, half = (m + n + 1) >> 1;
  let lo = 0, hi = m;
  while (lo <= hi) {
    const i = (lo + hi) >> 1;     // partition in a
    const j = half - i;           // partition in b
    const aLeft = i > 0 ? a[i-1] : -Infinity;
    const aRight = i < m ? a[i] : Infinity;
    const bLeft = j > 0 ? b[j-1] : -Infinity;
    const bRight = j < n ? b[j] : Infinity;
    if (aLeft <= bRight && bLeft <= aRight) {       // correct partition
      if ((m + n) % 2) return Math.max(aLeft, bLeft);
      return (Math.max(aLeft, bLeft) + Math.min(aRight, bRight)) / 2;
    } else if (aLeft > bRight) hi = i - 1;          // too far right in a
    else lo = i + 1;                                 // too far left in a
  }
  return 0;
}
```

#### 🧪 Walkthrough
`a=[1,3], b=[2]` → median **2**. `a=[1,2], b=[3,4]` → median **2.5**.

#### 🔁 Variations & Follow-ups
- A simpler O(m+n) merge exists; the binary search is the optimal follow-up.

---

### 8. Find Peak Element
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 162

#### 📋 Problem Statement
A peak is greater than its neighbors; return any peak's index in O(log n) (`nums[-1]=nums[n]=-∞`).

#### 🔍 Pattern Recognition
- "find a peak in log time" → binary search by comparing `mid` to `mid+1` (climb uphill).

#### ⚡ Optimized Approach
**Complexity:** Time O(log n), Space O(1).
```javascript
function solveOptimal(nums) {
  let lo = 0, hi = nums.length - 1;
  while (lo < hi) {
    const mid = lo + ((hi - lo) >> 1);
    if (nums[mid] < nums[mid + 1]) lo = mid + 1; // uphill to the right → peak is right
    else hi = mid;                                // downhill → peak is mid or left
  }
  return lo;
}
```

#### 🧪 Walkthrough
`[1,2,1,3,5,6,4]` → returns index of a peak (e.g., 5 or 1).

#### 🔁 Variations & Follow-ups
- Works because moving uphill always reaches a peak (boundaries are −∞).

---

### 9. Find First and Last Position of Element
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 34

#### 📋 Problem Statement
Return the start and end indices of `target` in a sorted array, or `[-1,-1]`.

#### 🔍 Pattern Recognition
- "first and last occurrence" → **lower bound** and **upper bound**.

#### ⚡ Optimized Approach
**Complexity:** Time O(log n), Space O(1).
```javascript
function solveOptimal(nums, target) {
  const lb = (t) => {                      // first index with nums[i] >= t
    let lo = 0, hi = nums.length;
    while (lo < hi) { const mid = (lo + hi) >> 1; if (nums[mid] < t) lo = mid + 1; else hi = mid; }
    return lo;
  };
  const start = lb(target);
  if (start === nums.length || nums[start] !== target) return [-1, -1];
  const end = lb(target + 1) - 1;          // one before first index > target
  return [start, end];
}
```

#### 🧪 Walkthrough
`[5,7,7,8,8,10], target=8` → `[3,4]`.

#### 🔁 Variations & Follow-ups
- Count occurrences = `upperBound - lowerBound`.

---

### 10. Split Array Largest Sum
**Difficulty:** Hard · **Asked at:** Amazon, Google · **LeetCode #:** 410

#### 📋 Problem Statement
Split `nums` into `k` contiguous subarrays; minimize the largest subarray sum.

#### 🔍 Pattern Recognition
- "minimize the maximum subarray sum with k splits" → **binary search on the answer** (the max-sum cap).

#### ⚡ Optimized Approach
**Key Insight:** for a candidate cap, greedily count how many subarrays are needed; feasible if ≤ k. The minimum feasible cap is the answer.
**Complexity:** Time O(n·log(sum)), Space O(1).
```javascript
function solveOptimal(nums, k) {
  const canSplit = (cap) => {
    let pieces = 1, cur = 0;
    for (const x of nums) {
      if (cur + x > cap) { pieces++; cur = x; }   // start a new subarray
      else cur += x;
    }
    return pieces <= k;
  };
  let lo = Math.max(...nums), hi = nums.reduce((a, b) => a + b, 0);
  while (lo < hi) {
    const mid = lo + ((hi - lo) >> 1);
    if (canSplit(mid)) hi = mid; else lo = mid + 1;
  }
  return lo;
}
```

#### 🧪 Walkthrough
`nums=[7,2,5,10,8], k=2` → answer **18** (`[7,2,5]` and `[10,8]`).

#### 🔁 Variations & Follow-ups
- Same template as Koko, Capacity to Ship Packages — "minimize the max feasible value."

➡️ Next: [03 · Advanced & Extras](./03-advanced-and-extras.md)
