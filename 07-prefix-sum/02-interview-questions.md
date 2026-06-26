# Prefix Sum — Interview Questions

## 📊 Problem Difficulty Map

| # | Problem | Difficulty | Companies | Pattern Used |
|---|---------|------------|-----------|--------------|
| 1 | Running Sum of 1D Array | Easy | Amazon | Build prefix |
| 2 | Range Sum Query — Immutable | Easy | Meta, Amazon | 1D prefix |
| 3 | Subarray Sum Equals K | Medium | Meta, Amazon, Google | Prefix + hashmap |
| 4 | Product of Array Except Self | Medium | Amazon, Meta | Prefix/suffix product |
| 5 | Continuous Subarray Sum | Medium | Amazon, Meta | Prefix % k + hashmap |
| 6 | Maximum Size Subarray Sum Equals K | Medium | Meta, Uber | Prefix + first-index map |
| 7 | Count of Range Sum | Hard | Google | Prefix + merge sort |
| 8 | Path Sum III | Medium | Amazon, Meta | Prefix sum on tree path |

---

## Problems

---

### 1. Running Sum of 1D Array
**Difficulty:** Easy · **Asked at:** Amazon · **LeetCode #:** 1480

#### 📋 Problem Statement
Return `runningSum` where `runningSum[i] = sum of nums[0..i]`.

#### 🔍 Pattern Recognition
- "running/cumulative sum" → literally the prefix-sum build.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(1) (in place).
```javascript
function solveOptimal(nums) {
  for (let i = 1; i < nums.length; i++) nums[i] += nums[i - 1];
  return nums;
}
```

#### 🧪 Walkthrough
`[1,2,3,4]` → `[1,3,6,10]`.

#### 🔁 Variations & Follow-ups
- Keep `nums` immutable → write to a new array.

---

### 2. Range Sum Query — Immutable
**Difficulty:** Easy · **Asked at:** Meta, Amazon · **LeetCode #:** 303

#### 📋 Problem Statement
Many `sumRange(i, j)` queries on a static array.

#### 🔍 Pattern Recognition
- "many range sums, no updates" → **precompute a 1D prefix array**.

#### 🐌 Brute Force
Sum the range per query → O(n) each → O(n·q) total.

#### ⚡ Optimized Approach
**Complexity:** Build O(n); each query O(1).
```javascript
class NumArray {
  constructor(nums) {
    this.prefix = [0];
    for (let i = 0; i < nums.length; i++) this.prefix[i + 1] = this.prefix[i] + nums[i];
  }
  sumRange(i, j) { return this.prefix[j + 1] - this.prefix[i]; }
}
```

#### 🧪 Walkthrough
`[-2,0,3,-5,2,-1]`: `sumRange(0,2)=prefix[3]-prefix[0]=1`.

#### 🔁 Variations & Follow-ups
- Mutable version (LC 307) → Fenwick / segment tree.

---

### 3. Subarray Sum Equals K
**Difficulty:** Medium · **Asked at:** Meta, Amazon, Google · **LeetCode #:** 560

#### 📋 Problem Statement
Count contiguous subarrays summing to `k` (values may be negative).

#### 🔍 Pattern Recognition
- "count subarrays sum = k, negatives allowed" → **prefix sum + hashmap** of prefix counts.

#### 🐌 Brute Force
All subarrays, O(n²).

#### ⚡ Optimized Approach
**Key Insight:** subarray `(i..j)` sums to k iff `prefix[j+1] - prefix[i] = k`. For each running prefix, add how many earlier prefixes equal `prefix - k`.
**Complexity:** Time O(n), Space O(n).
```javascript
function solveOptimal(nums, k) {
  const seen = new Map([[0, 1]]);   // empty prefix
  let prefix = 0, count = 0;
  for (const x of nums) {
    prefix += x;
    count += seen.get(prefix - k) || 0;
    seen.set(prefix, (seen.get(prefix) || 0) + 1);
  }
  return count;
}
```

#### 🧪 Walkthrough
`[1,2,1,2,1], k=3`: prefixes 1,3,4,6,7. Matches found at running prefixes 3 (→0 once), 4 (→1 once), 6 (→3 once), 7 (→4 once) → **4** subarrays.

#### 🔁 Variations & Follow-ups
- **Longest** such subarray → store first index of each prefix (problem 6).

---

### 4. Product of Array Except Self
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 238

#### 📋 Problem Statement
`answer[i]` = product of all elements except `nums[i]`. No division.

#### 🔍 Pattern Recognition
- "product except self" → **prefix product × suffix product**.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(1) extra.
```javascript
function solveOptimal(nums) {
  const n = nums.length, res = new Array(n).fill(1);
  let pre = 1;
  for (let i = 0; i < n; i++) { res[i] = pre; pre *= nums[i]; }      // left products
  let suf = 1;
  for (let i = n - 1; i >= 0; i--) { res[i] *= suf; suf *= nums[i]; } // × right products
  return res;
}
```

#### 🧪 Walkthrough
`[1,2,3,4]` → `[24,12,8,6]`.

#### 🔁 Variations & Follow-ups
- Handles zeros naturally (division approach would fail).

---

### 5. Continuous Subarray Sum
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 523

#### 📋 Problem Statement
Is there a subarray of length ≥ 2 whose sum is a multiple of `k`?

#### 🔍 Pattern Recognition
- "subarray sum divisible by k" → **prefix % k + hashmap**: two equal remainders bound a divisible subarray.

#### ⚡ Optimized Approach
**Key Insight:** if `prefix[j] % k == prefix[i] % k`, the subarray `(i..j)` sums to a multiple of k. Store the **first index** of each remainder to enforce length ≥ 2.
**Complexity:** Time O(n), Space O(min(n, k)).
```javascript
function solveOptimal(nums, k) {
  const firstIdx = new Map([[0, -1]]); // remainder 0 at virtual index -1
  let prefix = 0;
  for (let i = 0; i < nums.length; i++) {
    prefix += nums[i];
    const r = ((prefix % k) + k) % k;   // normalize negative remainder
    if (firstIdx.has(r)) {
      if (i - firstIdx.get(r) >= 2) return true;
    } else firstIdx.set(r, i);          // keep earliest index only
  }
  return false;
}
```

#### 🧪 Walkthrough
`[23,2,4,6,7], k=6`: prefixes 23,25,29,35,42 → remainders 5,1,5,5,0. Remainder 5 first at index 0, repeats at 2 → length 3 ≥ 2 → true.

#### 🔁 Variations & Follow-ups
- Watch `k` negative/zero edge cases; normalize remainder.

---

### 6. Maximum Size Subarray Sum Equals K
**Difficulty:** Medium · **Asked at:** Meta, Uber · **LeetCode #:** 325

#### 📋 Problem Statement
Length of the longest subarray summing to `k` (negatives allowed).

#### 🔍 Pattern Recognition
- "longest subarray sum = k" → prefix + map storing the **first** index of each prefix sum.

#### ⚡ Optimized Approach
**Key Insight:** if `prefix - k` was seen earlier, the subarray since then sums to k; the earliest occurrence gives the longest.
**Complexity:** Time O(n), Space O(n).
```javascript
function solveOptimal(nums, k) {
  const firstIdx = new Map([[0, -1]]);
  let prefix = 0, best = 0;
  for (let i = 0; i < nums.length; i++) {
    prefix += nums[i];
    if (firstIdx.has(prefix - k)) best = Math.max(best, i - firstIdx.get(prefix - k));
    if (!firstIdx.has(prefix)) firstIdx.set(prefix, i); // keep earliest
  }
  return best;
}
```

#### 🧪 Walkthrough
`[1,-1,5,-2,3], k=3` → longest is `[1,-1,5,-2]` length **4**.

#### 🔁 Variations & Follow-ups
- Contiguous array equal 0s/1s (LC 525): map 0→−1, find longest prefix-equal subarray.

---

### 7. Count of Range Sum
**Difficulty:** Hard · **Asked at:** Google · **LeetCode #:** 327

#### 📋 Problem Statement
Count pairs `(i, j)` with `lower ≤ prefix[j] - prefix[i] ≤ upper`.

#### 🔍 Pattern Recognition
- "count range sums in [lower, upper]" → prefix sums + **merge sort** (count cross-pairs during merge).

#### ⚡ Optimized Approach
**Key Insight:** for each prefix during merge, count earlier prefixes within `[prefix - upper, prefix - lower]`.
**Complexity:** Time O(n log n), Space O(n).
```javascript
function solveOptimal(nums, lower, upper) {
  const prefix = [0];
  for (const x of nums) prefix.push(prefix[prefix.length - 1] + x);
  let count = 0;
  const sort = (lo, hi) => {
    if (hi - lo <= 1) return;
    const mid = (lo + hi) >> 1;
    sort(lo, mid); sort(mid, hi);
    let j = mid, k = mid;
    for (let i = lo; i < mid; i++) {            // count valid right-side prefixes
      while (j < hi && prefix[j] - prefix[i] < lower) j++;
      while (k < hi && prefix[k] - prefix[i] <= upper) k++;
      count += k - j;
    }
    // merge step
    const merged = [];
    let a = lo, b = mid;
    while (a < mid && b < hi) merged.push(prefix[a] <= prefix[b] ? prefix[a++] : prefix[b++]);
    while (a < mid) merged.push(prefix[a++]);
    while (b < hi) merged.push(prefix[b++]);
    for (let i = 0; i < merged.length; i++) prefix[lo + i] = merged[i];
  };
  sort(0, prefix.length);
  return count;
}
```

#### 🧪 Walkthrough
`nums=[-2,5,-1], lower=-2, upper=2` → answer **3** (ranges [0,0], [2,2], [0,2]).

#### 🔁 Variations & Follow-ups
- Same merge-sort-counting framework solves "count smaller after self" and "reverse pairs."

---

### 8. Path Sum III
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 437

#### 📋 Problem Statement
Count downward root-to-node paths in a binary tree summing to `targetSum`.

#### 🔍 Pattern Recognition
- "count paths with sum = target on a tree" → **prefix sum along the path + hashmap**, exactly like Subarray Sum Equals K but on a DFS path.

#### ⚡ Optimized Approach
**Key Insight:** track running sum from root to the current node; a valid path ends here if `runningSum - target` was seen earlier on this path.
**Complexity:** Time O(n), Space O(h).
```javascript
function solveOptimal(root, targetSum) {
  const seen = new Map([[0, 1]]);
  let count = 0;
  const dfs = (node, sum) => {
    if (!node) return;
    sum += node.val;
    count += seen.get(sum - targetSum) || 0;     // paths ending at this node
    seen.set(sum, (seen.get(sum) || 0) + 1);
    dfs(node.left, sum);
    dfs(node.right, sum);
    seen.set(sum, seen.get(sum) - 1);            // backtrack: leave this path
  };
  dfs(root, 0);
  return count;
}
```

#### 🧪 Walkthrough
Tree with paths summing to target are counted as DFS descends; the backtrack keeps the map scoped to the current root-to-node path.

#### 🔁 Variations & Follow-ups
- The backtracking step is essential — forgetting it counts paths across siblings incorrectly.

➡️ Next: [03 · Advanced & Extras](./03-advanced-and-extras.md)
