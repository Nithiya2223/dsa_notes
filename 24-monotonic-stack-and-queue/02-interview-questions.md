# Monotonic Stack & Queue — Interview Questions

## 📊 Problem Difficulty Map

| # | Problem | Difficulty | Companies | Pattern Used |
|---|---------|------------|-----------|--------------|
| 1 | Daily Temperatures | Medium | Amazon, Google | Decreasing stack |
| 2 | Next Greater Element I | Easy | Amazon, Meta | Stack + hashmap |
| 3 | Next Greater Element II | Medium | Amazon, Google | Circular stack |
| 4 | Largest Rectangle in Histogram | Hard | Amazon, Google | Increasing stack |
| 5 | Trapping Rain Water (stack) | Hard | Amazon, Google, Meta | Stack |
| 6 | Remove K Digits | Medium | Amazon, Google | Greedy monotonic stack |

---

## Problems

---

### 1. Daily Temperatures
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 739

#### 📋 Problem Statement
For each day, days until a warmer temperature (0 if none).

#### 🔍 Pattern Recognition
- "next warmer day" = next greater element → **decreasing stack of indices**.

#### 🐌 Brute Force
For each day scan forward → O(n²).

#### ⚡ Optimized Approach — Time O(n), Space O(n)
```javascript
function solveOptimal(temps) {
  const res = new Array(temps.length).fill(0);
  const stack = []; // indices, decreasing temps
  for (let i = 0; i < temps.length; i++) {
    while (stack.length && temps[i] > temps[stack.at(-1)]) {
      const j = stack.pop();
      res[j] = i - j;            // days until warmer
    }
    stack.push(i);
  }
  return res;
}
```

#### 🧪 Walkthrough
`[73,74,75,71,69,72,76,73]` → `[1,1,4,2,1,1,0,0]`.

#### 🔁 Variations & Follow-ups
- Store indices for distances; values alone wouldn't give the gap.

---

### 2. Next Greater Element I
**Difficulty:** Easy · **Asked at:** Amazon, Meta · **LeetCode #:** 496

#### 📋 Problem Statement
For each element of `nums1` (a subset of `nums2`), find its next greater element in `nums2`.

#### 🔍 Pattern Recognition
- "next greater in another array" → monotonic stack over `nums2` + a **hashmap** of answers.

#### ⚡ Optimized Approach — Time O(n + m), Space O(n)
```javascript
function solveOptimal(nums1, nums2) {
  const nextGreater = new Map();
  const stack = [];
  for (const x of nums2) {
    while (stack.length && x > stack.at(-1)) nextGreater.set(stack.pop(), x);
    stack.push(x);
  }
  return nums1.map(x => nextGreater.get(x) ?? -1);
}
```

#### 🧪 Walkthrough
`nums2=[1,3,4,2]` → map {1:3, 3:4}; `nums1=[4,1,2]` → `[-1,3,-1]`.

#### 🔁 Variations & Follow-ups
- Circular array → problem 3.

---

### 3. Next Greater Element II
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 503

#### 📋 Problem Statement
Circular array; find each element's next greater (wrap around).

#### 🔍 Pattern Recognition
- "circular next greater" → iterate **2n** times, indexing modulo n.

#### ⚡ Optimized Approach — Time O(n), Space O(n)
```javascript
function solveOptimal(nums) {
  const n = nums.length, res = new Array(n).fill(-1), stack = [];
  for (let i = 0; i < 2 * n; i++) {
    const x = nums[i % n];
    while (stack.length && x > nums[stack.at(-1)]) res[stack.pop()] = x;
    if (i < n) stack.push(i);     // only push real indices once
  }
  return res;
}
```

#### 🧪 Walkthrough
`[1,2,1]` → `[2,-1,2]` (the last 1 wraps to find the leading 2).

#### 🔁 Variations & Follow-ups
- The double pass simulates the wrap-around without copying the array.

---

### 4. Largest Rectangle in Histogram
**Difficulty:** Hard · **Asked at:** Amazon, Google · **LeetCode #:** 84

#### 📋 Problem Statement
Largest rectangle area in a bar-height histogram.

#### 🔍 Pattern Recognition
- "max rectangle bounded by shorter bars" → **increasing stack**; pop on a shorter bar to compute area.

#### ⚡ Optimized Approach — Time O(n), Space O(n)
```javascript
function solveOptimal(heights) {
  const stack = []; let best = 0;
  for (let i = 0; i <= heights.length; i++) {
    const h = i === heights.length ? 0 : heights[i]; // sentinel flushes the stack
    while (stack.length && heights[stack.at(-1)] >= h) {
      const height = heights[stack.pop()];
      const width = stack.length ? i - stack.at(-1) - 1 : i;
      best = Math.max(best, height * width);
    }
    stack.push(i);
  }
  return best;
}
```

#### 🧪 Walkthrough
`[2,1,5,6,2,3]` → **10** (bars 5,6 spanning width 2).

#### 🔁 Variations & Follow-ups
- Maximal Rectangle (LC 85): build a histogram per row and run this.

---

### 5. Trapping Rain Water (stack approach)
**Difficulty:** Hard · **Asked at:** Amazon, Google, Meta · **LeetCode #:** 42

#### 📋 Problem Statement
Total water trapped between bars.

#### 🔍 Pattern Recognition
- "water trapped between walls" → **monotonic stack**; when a taller bar appears, pop and add the water it caps.

#### ⚡ Optimized Approach — Time O(n), Space O(n)
```javascript
function solveOptimal(height) {
  const stack = []; let total = 0; // indices, decreasing heights
  for (let i = 0; i < height.length; i++) {
    while (stack.length && height[i] > height[stack.at(-1)]) {
      const bottom = stack.pop();
      if (!stack.length) break;                    // no left wall
      const left = stack.at(-1);
      const width = i - left - 1;
      const boundedHeight = Math.min(height[i], height[left]) - height[bottom];
      total += width * boundedHeight;
    }
    stack.push(i);
  }
  return total;
}
```

#### 🧪 Walkthrough
`[0,1,0,2,1,0,1,3,2,1,2,1]` → **6**.

#### 🔁 Variations & Follow-ups
- Two-pointer version is O(1) space (folder 05); both are valid.

---

### 6. Remove K Digits
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 402

#### 📋 Problem Statement
Remove `k` digits from a number string to make the smallest possible number.

#### 🔍 Pattern Recognition
- "smallest number after removing k" → **greedy monotonic (increasing) stack**: pop a larger digit when a smaller one follows, while budget remains.

#### ⚡ Optimized Approach — Time O(n), Space O(n)
```javascript
function solveOptimal(num, k) {
  const stack = [];
  for (const d of num) {
    while (k > 0 && stack.length && stack.at(-1) > d) { stack.pop(); k--; } // remove a bigger leading digit
    stack.push(d);
  }
  while (k > 0) { stack.pop(); k--; }            // leftover removals from the end
  const res = stack.join('').replace(/^0+/, ''); // strip leading zeros
  return res === '' ? '0' : res;
}
```

#### 🧪 Walkthrough
`num="1432219", k=3` → "1219".

#### 🔁 Variations & Follow-ups
- Create Maximum Number (LC 321), Remove Duplicate Letters (LC 316) use the same greedy stack.

➡️ Next: [03 · Advanced & Extras](./03-advanced-and-extras.md)
