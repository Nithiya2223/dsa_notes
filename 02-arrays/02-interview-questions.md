# Arrays — Interview Questions

## 📊 Problem Difficulty Map

| # | Problem | Difficulty | Companies | Pattern Used |
|---|---------|------------|-----------|--------------|
| 1 | Two Sum | Easy | Google, Amazon, Meta | HashMap |
| 2 | Best Time to Buy and Sell Stock | Easy | Amazon, Meta, Bloomberg | One-pass min tracking |
| 3 | Contains Duplicate | Easy | Google, Amazon | HashSet |
| 4 | Product of Array Except Self | Medium | Amazon, Meta, Apple | Prefix/Suffix products |
| 5 | Maximum Subarray | Medium | Amazon, Microsoft, LinkedIn | Kadane's |
| 6 | Maximum Product Subarray | Medium | Amazon, LinkedIn | Kadane's (min/max) |
| 7 | Find Minimum in Rotated Sorted Array | Medium | Amazon, Microsoft | Binary search |
| 8 | Search in Rotated Sorted Array | Medium | Amazon, Meta, Google | Binary search |
| 9 | 3Sum | Medium | Meta, Amazon, Google | Sort + Two pointers |
| 10 | Container With Most Water | Medium | Amazon, Meta | Two pointers |
| 11 | Trapping Rain Water | Hard | Amazon, Google, Meta | Two pointers |
| 12 | Next Permutation | Medium | Google, Meta | Array scan |
| 13 | Rotate Array | Medium | Amazon, Microsoft | Reversal trick |
| 14 | Merge Intervals (intro) | Medium | Google, Meta, Amazon | Sort + sweep |
| 15 | Move Zeroes | Easy | Meta, Amazon | Two pointers (write index) |

---

## Problems

---

### 1. Two Sum
**Difficulty:** Easy
**Asked at:** Google, Amazon, Meta, Apple
**LeetCode #:** 1

#### 📋 Problem Statement
Given an array of integers `nums` and an integer `target`, return the **indices** of the two numbers
that add up to `target`. Exactly one solution exists; you may not use the same element twice.
Constraints: `2 ≤ nums.length ≤ 10⁴`, values and target can be negative.

#### 🔍 Pattern Recognition
- "two numbers that add up to target" → pairing problem.
- The signal "have I already seen the number I need?" → **HashMap**.
- Core insight: for each `x`, its partner is the fixed value `target - x`.

#### 🐌 Brute Force Approach
**Intuition:** check every pair.
**Steps:** 1) loop `i`; 2) loop `j > i`; 3) if `nums[i]+nums[j]===target`, return `[i,j]`.
**Complexity:** Time O(n²), Space O(1).
**Why it's slow:** the inner loop re-scans the array for every `i`.

```javascript
// Brute force
function solveBrute(nums, target) {
  for (let i = 0; i < nums.length; i++) {
    for (let j = i + 1; j < nums.length; j++) {
      if (nums[i] + nums[j] === target) return [i, j];
    }
  }
  return [];
}
```

#### ⚡ Optimized Approach
**Key Insight:** as you scan, remember each value's index; for the current value, check if its
complement is already remembered.
**Why it works:** a hashmap lookup is O(1), so the inner search disappears.
**Steps:** 1) for each `i`, compute `need = target - nums[i]`; 2) if `need` is in the map, return; 3) else store `nums[i] -> i`.
**Complexity:** Time O(n), Space O(n).
**Why it's faster:** replaced the O(n) inner scan with an O(1) map lookup.

```javascript
// Optimized — HashMap
function solveOptimal(nums, target) {
  const seen = new Map();              // value -> index
  for (let i = 0; i < nums.length; i++) {
    const need = target - nums[i];     // the partner we want
    if (seen.has(need)) return [seen.get(need), i];
    seen.set(nums[i], i);              // remember current value
  }
  return [];
}
```

#### 🧪 Walkthrough with Example
`nums = [2, 7, 11, 15], target = 9`
- i=0, x=2, need=7 → map empty, store {2:0}
- i=1, x=7, need=2 → 2 is in map (index 0) → return `[0, 1]` ✅

#### 🔁 Variations & Follow-ups
- **Sorted input?** Use two pointers, O(n) time O(1) space (see Two Sum II).
- **Return values not indices?** Same map approach.
- **All pairs?** Collect every match instead of returning early; watch for duplicates.

---

### 2. Best Time to Buy and Sell Stock
**Difficulty:** Easy
**Asked at:** Amazon, Meta, Bloomberg
**LeetCode #:** 121

#### 📋 Problem Statement
`prices[i]` is the price on day `i`. Buy on one day, sell on a **later** day. Return the max profit,
or 0 if no profit is possible.

#### 🔍 Pattern Recognition
- "buy low, sell high later" → track the **minimum price so far** while scanning forward.
- Signal: a single pass with a running min/best → linear scan pattern.

#### 🐌 Brute Force Approach
**Intuition:** try every buy/sell pair.
**Complexity:** Time O(n²), Space O(1).
**Why it's slow:** re-examines all later days for each buy day.

```javascript
function solveBrute(prices) {
  let best = 0;
  for (let i = 0; i < prices.length; i++)
    for (let j = i + 1; j < prices.length; j++)
      best = Math.max(best, prices[j] - prices[i]);
  return best;
}
```

#### ⚡ Optimized Approach
**Key Insight:** the best sell on day `i` uses the lowest price seen *before* `i`.
**Why it works:** profit = today's price − cheapest day so far; track both in one pass.
**Complexity:** Time O(n), Space O(1).

```javascript
function solveOptimal(prices) {
  let minPrice = Infinity, best = 0;
  for (const p of prices) {
    minPrice = Math.min(minPrice, p);   // cheapest day so far
    best = Math.max(best, p - minPrice);// best profit selling today
  }
  return best;
}
```

#### 🧪 Walkthrough with Example
`[7,1,5,3,6,4]`: min/best evolves 7/0 → 1/0 → 1/4 → 1/4 → 1/5 → 1/5. Answer **5** (buy 1, sell 6).

#### 🔁 Variations & Follow-ups
- **Multiple transactions?** Greedy: sum all positive day-to-day gains (LC 122).
- **At most k transactions?** DP (LC 188).
- **With cooldown?** DP state machine (LC 309).

---

### 3. Contains Duplicate
**Difficulty:** Easy
**Asked at:** Google, Amazon
**LeetCode #:** 217

#### 📋 Problem Statement
Return `true` if any value appears at least twice, else `false`.

#### 🔍 Pattern Recognition
- "does any value repeat?" → "have I seen this before?" → **HashSet**.

#### 🐌 Brute Force Approach
Every pair, O(n²) time, O(1) space — too slow for large n.

```javascript
function solveBrute(nums) {
  for (let i = 0; i < nums.length; i++)
    for (let j = i + 1; j < nums.length; j++)
      if (nums[i] === nums[j]) return true;
  return false;
}
```

#### ⚡ Optimized Approach
**Key Insight:** add to a set; if it's already there, it's a duplicate.
**Complexity:** Time O(n), Space O(n).

```javascript
function solveOptimal(nums) {
  const seen = new Set();
  for (const x of nums) {
    if (seen.has(x)) return true;
    seen.add(x);
  }
  return false;
}
// One-liner: return new Set(nums).size !== nums.length;
```

#### 🧪 Walkthrough with Example
`[1,2,3,1]`: add 1,2,3; see 1 again → `true`.

#### 🔁 Variations & Follow-ups
- **Within distance k?** Sliding window of a set (LC 219).
- **O(1) space allowed?** Sort first (O(n log n)) then scan adjacent.

---

### 4. Product of Array Except Self
**Difficulty:** Medium
**Asked at:** Amazon, Meta, Apple
**LeetCode #:** 238

#### 📋 Problem Statement
Return `answer` where `answer[i]` = product of all elements except `nums[i]`. **No division allowed**,
and aim for O(n) time. The output array doesn't count as extra space.

#### 🔍 Pattern Recognition
- "everything except self" + "no division" → **prefix and suffix products**.

#### 🐌 Brute Force Approach
For each `i`, multiply all others → O(n²).

```javascript
function solveBrute(nums) {
  return nums.map((_, i) =>
    nums.reduce((p, v, j) => (j === i ? p : p * v), 1));
}
```

#### ⚡ Optimized Approach
**Key Insight:** `answer[i] = (product of everything left of i) * (product of everything right of i)`.
**Why it works:** build left products in one pass, then multiply by right products in a second pass —
reusing the output array to keep O(1) extra space.
**Complexity:** Time O(n), Space O(1) extra.

```javascript
function solveOptimal(nums) {
  const n = nums.length;
  const res = new Array(n).fill(1);
  let prefix = 1;
  for (let i = 0; i < n; i++) {        // res[i] = product of everything to the LEFT
    res[i] = prefix;
    prefix *= nums[i];
  }
  let suffix = 1;
  for (let i = n - 1; i >= 0; i--) {   // multiply by product of everything to the RIGHT
    res[i] *= suffix;
    suffix *= nums[i];
  }
  return res;
}
```

#### 🧪 Walkthrough with Example
`[1,2,3,4]`. Left pass res=`[1,1,2,6]`. Right pass: i3 ×1→6, suffix4; i2 ×4→8, suffix12; i1 ×12→24, suffix24; i0 ×24→24. Result `[24,12,8,6]`. ✅

#### 🔁 Variations & Follow-ups
- **Contains zeros?** This handles them naturally (the division approach would break).
- **Sum except self?** total − nums[i].

---

### 5. Maximum Subarray (Kadane's)
**Difficulty:** Medium
**Asked at:** Amazon, Microsoft, LinkedIn
**LeetCode #:** 53

#### 📋 Problem Statement
Find the contiguous subarray with the largest sum and return that sum.

#### 🔍 Pattern Recognition
- "maximum sum contiguous subarray" → **Kadane's** (DP on arrays).
- Insight: a running sum should restart whenever it becomes a drag (negative).

#### 🐌 Brute Force Approach
Sum every subarray, O(n²) (or O(n³) naively).

```javascript
function solveBrute(nums) {
  let best = -Infinity;
  for (let i = 0; i < nums.length; i++) {
    let sum = 0;
    for (let j = i; j < nums.length; j++) { sum += nums[j]; best = Math.max(best, sum); }
  }
  return best;
}
```

#### ⚡ Optimized Approach
**Key Insight:** at each index, either extend the previous subarray or start fresh — whichever is bigger.
**Complexity:** Time O(n), Space O(1).

```javascript
function solveOptimal(nums) {
  let cur = nums[0], best = nums[0];
  for (let i = 1; i < nums.length; i++) {
    cur = Math.max(nums[i], cur + nums[i]); // extend or restart
    best = Math.max(best, cur);
  }
  return best;
}
```

#### 🧪 Walkthrough with Example
`[-2,1,-3,4,-1,2,1,-5,4]`: cur tracks ...4,3,5,6,1,5; best peaks at **6** (subarray `[4,-1,2,1]`).

#### 🔁 Variations & Follow-ups
- **Return the subarray itself?** Track start/end indices when `cur` restarts/updates best.
- **Circular array?** Max of normal Kadane and (total − min subarray) (LC 918).

---

### 6. Maximum Product Subarray
**Difficulty:** Medium
**Asked at:** Amazon, LinkedIn
**LeetCode #:** 152

#### 📋 Problem Statement
Find the contiguous subarray with the largest **product** and return it.

#### 🔍 Pattern Recognition
- Like Kadane's, but **negatives flip sign** — a min can become the max after multiplying by a negative.
- Track **both** running max and running min.

#### 🐌 Brute Force Approach
All subarrays, O(n²).

#### ⚡ Optimized Approach
**Key Insight:** keep `curMax` and `curMin`; on a negative number they swap roles.
**Complexity:** Time O(n), Space O(1).

```javascript
function solveOptimal(nums) {
  let curMax = nums[0], curMin = nums[0], best = nums[0];
  for (let i = 1; i < nums.length; i++) {
    const x = nums[i];
    if (x < 0) [curMax, curMin] = [curMin, curMax]; // negative flips max/min
    curMax = Math.max(x, curMax * x);
    curMin = Math.min(x, curMin * x);
    best = Math.max(best, curMax);
  }
  return best;
}
```

#### 🧪 Walkthrough with Example
`[2,3,-2,4]`: best stays 6 then 4 → answer **6**. `[-2,3,-4]`: negatives → max product **24**.

#### 🔁 Variations & Follow-ups
- **Contains zeros?** Zero resets both curMax/curMin to the current element naturally.

---

### 7. Find Minimum in Rotated Sorted Array
**Difficulty:** Medium
**Asked at:** Amazon, Microsoft
**LeetCode #:** 153

#### 📋 Problem Statement
A sorted array rotated at an unknown pivot (distinct values). Find the minimum in O(log n).

#### 🔍 Pattern Recognition
- "sorted but rotated" + "O(log n)" → **modified binary search**.
- The minimum is the only element smaller than its predecessor (the rotation point).

#### 🐌 Brute Force Approach
Linear scan for the min, O(n). Ignores the log-n hint.

#### ⚡ Optimized Approach
**Key Insight:** compare `mid` to `right`. If `nums[mid] > nums[right]`, the min is to the right; else it's at `mid` or left.
**Complexity:** Time O(log n), Space O(1).

```javascript
function solveOptimal(nums) {
  let lo = 0, hi = nums.length - 1;
  while (lo < hi) {
    const mid = (lo + hi) >> 1;
    if (nums[mid] > nums[hi]) lo = mid + 1;  // min is in the right half
    else hi = mid;                           // min is at mid or to the left
  }
  return nums[lo];
}
```

#### 🧪 Walkthrough with Example
`[4,5,6,7,0,1,2]`: mid=7>2 → lo=4; mid=0<2 → hi=4; lo==hi=4 → **0**.

#### 🔁 Variations & Follow-ups
- **With duplicates?** When `nums[mid]==nums[hi]`, shrink `hi--` (worst case O(n)) (LC 154).

---

### 8. Search in Rotated Sorted Array
**Difficulty:** Medium
**Asked at:** Amazon, Meta, Google
**LeetCode #:** 33

#### 📋 Problem Statement
Search `target` in a rotated sorted array of distinct ints; return its index or -1, in O(log n).

#### 🔍 Pattern Recognition
- Rotated sorted + log n → binary search where **one half is always sorted**; decide which half to keep.

#### ⚡ Optimized Approach
**Key Insight:** at each step one side `[lo..mid]` or `[mid..hi]` is sorted; check if target lies within the sorted side.
**Complexity:** Time O(log n), Space O(1).

```javascript
function solveOptimal(nums, target) {
  let lo = 0, hi = nums.length - 1;
  while (lo <= hi) {
    const mid = (lo + hi) >> 1;
    if (nums[mid] === target) return mid;
    if (nums[lo] <= nums[mid]) {                 // left half sorted
      if (nums[lo] <= target && target < nums[mid]) hi = mid - 1;
      else lo = mid + 1;
    } else {                                     // right half sorted
      if (nums[mid] < target && target <= nums[hi]) lo = mid + 1;
      else hi = mid - 1;
    }
  }
  return -1;
}
```

#### 🧪 Walkthrough with Example
`[4,5,6,7,0,1,2]`, target 0: mid=7, left sorted, 0 not in [4,7) → lo=4; mid=0 → found at index 4.

#### 🔁 Variations & Follow-ups
- **Duplicates?** May degrade to O(n) (LC 81).

---

### 9. 3Sum
**Difficulty:** Medium
**Asked at:** Meta, Amazon, Google
**LeetCode #:** 15

#### 📋 Problem Statement
Return all **unique** triplets `[a,b,c]` with `a+b+c=0`.

#### 🔍 Pattern Recognition
- "triplet summing to target" → **sort + fix one + two pointers** for the other two.
- Sorting enables two pointers and makes duplicate-skipping easy.

#### 🐌 Brute Force Approach
Three nested loops, O(n³), plus a set to dedupe. Too slow.

#### ⚡ Optimized Approach
**Key Insight:** sort; for each `i`, two-pointer the rest for `-nums[i]`; skip duplicates.
**Complexity:** Time O(n²), Space O(1) (excluding output).

```javascript
function solveOptimal(nums) {
  nums.sort((a, b) => a - b);
  const res = [];
  for (let i = 0; i < nums.length - 2; i++) {
    if (i > 0 && nums[i] === nums[i - 1]) continue; // skip dup for first element
    let l = i + 1, r = nums.length - 1;
    while (l < r) {
      const sum = nums[i] + nums[l] + nums[r];
      if (sum < 0) l++;
      else if (sum > 0) r--;
      else {
        res.push([nums[i], nums[l], nums[r]]);
        while (l < r && nums[l] === nums[l + 1]) l++; // skip dup
        while (l < r && nums[r] === nums[r - 1]) r--; // skip dup
        l++; r--;
      }
    }
  }
  return res;
}
```

#### 🧪 Walkthrough with Example
`[-1,0,1,2,-1,-4]` → sorted `[-4,-1,-1,0,1,2]`. i at -1: pointers find `[-1,-1,2]` and `[-1,0,1]`. Result `[[-1,-1,2],[-1,0,1]]`.

#### 🔁 Variations & Follow-ups
- **3Sum Closest** (LC 16): track closest sum to target.
- **4Sum** (LC 18): one more outer loop → O(n³).

---

### 10. Container With Most Water
**Difficulty:** Medium
**Asked at:** Amazon, Meta
**LeetCode #:** 11

#### 📋 Problem Statement
Heights `height[i]`. Pick two lines forming a container with the x-axis; maximize the water area.

#### 🔍 Pattern Recognition
- "two ends, maximize area" → **two pointers from both ends**.
- Area limited by the shorter line, so move the shorter pointer inward.

#### 🐌 Brute Force Approach
All pairs, O(n²).

#### ⚡ Optimized Approach
**Key Insight:** moving the taller line can't help (width shrinks, height capped by shorter); move the shorter line to *possibly* find a taller one.
**Complexity:** Time O(n), Space O(1).

```javascript
function solveOptimal(height) {
  let l = 0, r = height.length - 1, best = 0;
  while (l < r) {
    const area = Math.min(height[l], height[r]) * (r - l);
    best = Math.max(best, area);
    if (height[l] < height[r]) l++; else r--; // move the shorter wall
  }
  return best;
}
```

#### 🧪 Walkthrough with Example
`[1,8,6,2,5,4,8,3,7]` → max area **49** (between the 8 at index 1 and 7 at index 8).

#### 🔁 Variations & Follow-ups
- Don't confuse with Trapping Rain Water (that sums trapped water, not a single container).

---

### 11. Trapping Rain Water
**Difficulty:** Hard
**Asked at:** Amazon, Google, Meta
**LeetCode #:** 42

#### 📋 Problem Statement
Given bar heights, compute total water trapped after raining.

#### 🔍 Pattern Recognition
- Water above bar `i` = `min(maxLeft, maxRight) - height[i]`.
- "trapped between walls" → two pointers tracking running max from each side.

#### 🐌 Brute Force Approach
For each bar, scan left and right for the maxes → O(n²). Or precompute arrays of left/right max → O(n) time, O(n) space.

```javascript
function solvePrecompute(h) {
  const n = h.length; if (!n) return 0;
  const left = [], right = [];
  left[0] = h[0]; for (let i = 1; i < n; i++) left[i] = Math.max(left[i-1], h[i]);
  right[n-1] = h[n-1]; for (let i = n-2; i >= 0; i--) right[i] = Math.max(right[i+1], h[i]);
  let total = 0;
  for (let i = 0; i < n; i++) total += Math.min(left[i], right[i]) - h[i];
  return total;
}
```

#### ⚡ Optimized Approach
**Key Insight:** two pointers; the side with the smaller running max determines the water, so process that side.
**Complexity:** Time O(n), Space O(1).

```javascript
function solveOptimal(h) {
  let l = 0, r = h.length - 1, leftMax = 0, rightMax = 0, total = 0;
  while (l < r) {
    if (h[l] < h[r]) {                    // left wall is the limiter
      leftMax = Math.max(leftMax, h[l]);
      total += leftMax - h[l];
      l++;
    } else {
      rightMax = Math.max(rightMax, h[r]);
      total += rightMax - h[r];
      r--;
    }
  }
  return total;
}
```

#### 🧪 Walkthrough with Example
`[0,1,0,2,1,0,1,3,2,1,2,1]` → **6** units trapped.

#### 🔁 Variations & Follow-ups
- **2D version (Trapping Rain Water II)** uses a min-heap (LC 407).

---

### 12. Next Permutation
**Difficulty:** Medium
**Asked at:** Google, Meta
**LeetCode #:** 31

#### 📋 Problem Statement
Rearrange `nums` into the next lexicographically greater permutation in place; if none, the smallest (sorted ascending).

#### 🔍 Pattern Recognition
- "next lexicographic arrangement" → a known **array-scan algorithm**: find pivot, swap, reverse suffix.

#### ⚡ Optimized Approach
**Key Insight:** find the rightmost ascending pair (pivot), swap pivot with the next-larger element to its right, then reverse the suffix to make it minimal.
**Complexity:** Time O(n), Space O(1).

```javascript
function solveOptimal(nums) {
  let i = nums.length - 2;
  while (i >= 0 && nums[i] >= nums[i + 1]) i--;     // 1) find pivot
  if (i >= 0) {
    let j = nums.length - 1;
    while (nums[j] <= nums[i]) j--;                  // 2) find next-larger to the right
    [nums[i], nums[j]] = [nums[j], nums[i]];         // 3) swap
  }
  let l = i + 1, r = nums.length - 1;                // 4) reverse the suffix
  while (l < r) { [nums[l], nums[r]] = [nums[r], nums[l]]; l++; r--; }
  return nums;
}
```

#### 🧪 Walkthrough with Example
`[1,2,3]`→`[1,3,2]`. `[3,2,1]`→`[1,2,3]`. `[1,1,5]`→`[1,5,1]`.

#### 🔁 Variations & Follow-ups
- **Previous permutation?** Mirror the logic (find descending pivot).

---

### 13. Rotate Array
**Difficulty:** Medium
**Asked at:** Amazon, Microsoft
**LeetCode #:** 189

#### 📋 Problem Statement
Rotate `nums` to the right by `k` steps, in place.

#### 🔍 Pattern Recognition
- "rotate in place, O(1) space" → the **triple reversal** trick.

#### 🐌 Brute Force Approach
Rotate one step `k` times → O(n·k). Or use an extra array → O(n) time, O(n) space.

#### ⚡ Optimized Approach
**Key Insight:** reverse the whole array, then reverse the first `k` and the rest.
**Complexity:** Time O(n), Space O(1).

```javascript
function solveOptimal(nums, k) {
  k %= nums.length;
  const reverse = (l, r) => { while (l < r) { [nums[l],nums[r]]=[nums[r],nums[l]]; l++; r--; } };
  reverse(0, nums.length - 1);   // whole
  reverse(0, k - 1);             // first k
  reverse(k, nums.length - 1);   // rest
  return nums;
}
```

#### 🧪 Walkthrough with Example
`[1,2,3,4,5,6,7]`, k=3 → reverse all `[7,6,5,4,3,2,1]` → first 3 `[5,6,7,...]` → rest → `[5,6,7,1,2,3,4]`. ✅

#### 🔁 Variations & Follow-ups
- **Left rotation by k?** Equivalent to right rotation by `n-k`.

---

### 14. Merge Intervals (intro)
**Difficulty:** Medium
**Asked at:** Google, Meta, Amazon
**LeetCode #:** 56

#### 📋 Problem Statement
Given intervals, merge all overlapping ones.

#### 🔍 Pattern Recognition
- "intervals / overlaps" → **sort by start, then sweep** and merge. (Deep dive in folder 23.)

#### ⚡ Optimized Approach
**Key Insight:** after sorting by start, an interval overlaps the last merged one iff its start ≤ that one's end.
**Complexity:** Time O(n log n), Space O(n).

```javascript
function solveOptimal(intervals) {
  intervals.sort((a, b) => a[0] - b[0]);
  const res = [intervals[0]];
  for (let i = 1; i < intervals.length; i++) {
    const last = res[res.length - 1];
    if (intervals[i][0] <= last[1]) last[1] = Math.max(last[1], intervals[i][1]); // overlap → extend
    else res.push(intervals[i]);                                                   // disjoint → new
  }
  return res;
}
```

#### 🧪 Walkthrough with Example
`[[1,3],[2,6],[8,10],[15,18]]` → `[[1,6],[8,10],[15,18]]`.

#### 🔁 Variations & Follow-ups
- **Insert Interval** (LC 57), **Non-overlapping** (LC 435) — see folder 23.

---

### 15. Move Zeroes
**Difficulty:** Easy
**Asked at:** Meta, Amazon
**LeetCode #:** 283

#### 📋 Problem Statement
Move all `0`s to the end while keeping the relative order of non-zeros. In place.

#### 🔍 Pattern Recognition
- "compact non-zeros in place" → **write index (slow/fast pointer)**.

#### ⚡ Optimized Approach
**Key Insight:** a write pointer places each non-zero; fill the rest with zeros.
**Complexity:** Time O(n), Space O(1).

```javascript
function solveOptimal(nums) {
  let w = 0;                              // write index
  for (let r = 0; r < nums.length; r++)
    if (nums[r] !== 0) nums[w++] = nums[r];
  while (w < nums.length) nums[w++] = 0;  // fill remaining with zeros
  return nums;
}
```

#### 🧪 Walkthrough with Example
`[0,1,0,3,12]`: writes 1,3,12 → `[1,3,12,?,?]`, fill zeros → `[1,3,12,0,0]`. ✅

#### 🔁 Variations & Follow-ups
- **Minimize writes?** Swap only when needed instead of overwriting then filling.
- **Move a specific value?** Generalize the condition.

➡️ Next: [03 · Advanced & Extras](./03-advanced-and-extras.md)
