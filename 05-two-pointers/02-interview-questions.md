# Two Pointers — Interview Questions

## 📊 Problem Difficulty Map

| # | Problem | Difficulty | Companies | Pattern Used |
|---|---------|------------|-----------|--------------|
| 1 | Valid Palindrome | Easy | Meta, Amazon | Opposite ends |
| 2 | Two Sum II (sorted) | Medium | Amazon, Apple | Opposite ends |
| 3 | 3Sum | Medium | Meta, Amazon, Google | Fix one + opposite ends |
| 4 | 3Sum Closest | Medium | Amazon, Meta | Fix one + opposite ends |
| 5 | Container With Most Water | Medium | Amazon, Meta | Opposite ends (greedy) |
| 6 | Trapping Rain Water | Hard | Amazon, Google, Meta | Opposite ends + running max |
| 7 | Remove Duplicates from Sorted Array | Easy | Microsoft, Amazon | Slow/fast write |
| 8 | Remove Element | Easy | Amazon | Slow/fast write |
| 9 | Sort Colors (Dutch Flag) | Medium | Amazon, Meta | Three pointers |
| 10 | Linked List Cycle II (intro) | Medium | Amazon, Microsoft | Fast & slow |

---

## Problems

---

### 1. Valid Palindrome
**Difficulty:** Easy · **Asked at:** Meta, Amazon · **LeetCode #:** 125

#### 📋 Problem Statement
Ignoring case and non-alphanumerics, is the string a palindrome?

#### 🔍 Pattern Recognition
- "reads same both ways" → **opposite-ends two pointers** skipping junk.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(s) {
  const ok = c => /[a-z0-9]/i.test(c);
  let l = 0, r = s.length - 1;
  while (l < r) {
    while (l < r && !ok(s[l])) l++;
    while (l < r && !ok(s[r])) r--;
    if (s[l].toLowerCase() !== s[r].toLowerCase()) return false;
    l++; r--;
  }
  return true;
}
```

#### 🧪 Walkthrough
`"race a car"` → cleaned "raceacar" → 'r' vs 'r', ... 'e' vs 'a' mismatch → false.

#### 🔁 Variations & Follow-ups
- Allow one deletion (LC 680): on mismatch, try skipping left or right and recheck.

---

### 2. Two Sum II — Input Array Is Sorted
**Difficulty:** Medium · **Asked at:** Amazon, Apple · **LeetCode #:** 167

#### 📋 Problem Statement
Sorted 1-indexed array; return the 1-based indices of the two numbers summing to target.

#### 🔍 Pattern Recognition
- "sorted" + "pair summing to target" → **opposite ends** (no extra space, unlike the hashmap version).

#### ⚡ Optimized Approach
**Key Insight:** sum too small → move left up; too big → move right down.
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(numbers, target) {
  let l = 0, r = numbers.length - 1;
  while (l < r) {
    const sum = numbers[l] + numbers[r];
    if (sum === target) return [l + 1, r + 1]; // 1-indexed
    if (sum < target) l++; else r--;
  }
  return [];
}
```

#### 🧪 Walkthrough
`[2,7,11,15], t=9`: 2+15=17>9 → r--; 2+11=13>9 → r--; 2+7=9 → `[1,2]`.

#### 🔁 Variations & Follow-ups
- Unsorted → hashmap (folder 04). Count all pairs → continue scanning past matches.

---

### 3. 3Sum
**Difficulty:** Medium · **Asked at:** Meta, Amazon, Google · **LeetCode #:** 15

#### 📋 Problem Statement
All unique triplets summing to 0.

#### 🔍 Pattern Recognition
- "triplet sums to target" → **sort, fix one, two-pointer the rest**; skip duplicates.

#### 🐌 Brute Force
Triple loop + dedup set → O(n³).

#### ⚡ Optimized Approach
**Complexity:** Time O(n²), Space O(1) excluding output.
```javascript
function solveOptimal(nums) {
  nums.sort((a, b) => a - b);
  const res = [];
  for (let i = 0; i < nums.length - 2; i++) {
    if (nums[i] > 0) break;                      // no positive triple can sum to 0
    if (i > 0 && nums[i] === nums[i - 1]) continue;
    let l = i + 1, r = nums.length - 1;
    while (l < r) {
      const sum = nums[i] + nums[l] + nums[r];
      if (sum < 0) l++;
      else if (sum > 0) r--;
      else {
        res.push([nums[i], nums[l], nums[r]]);
        while (l < r && nums[l] === nums[l + 1]) l++;
        while (l < r && nums[r] === nums[r - 1]) r--;
        l++; r--;
      }
    }
  }
  return res;
}
```

#### 🧪 Walkthrough
`[-1,0,1,2,-1,-4]` sorted `[-4,-1,-1,0,1,2]` → `[[-1,-1,2],[-1,0,1]]`.

#### 🔁 Variations & Follow-ups
- 4Sum: two fixed loops + two pointers → O(n³). 3Sum Closest: problem 4.

---

### 4. 3Sum Closest
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 16

#### 📋 Problem Statement
Return the sum of the triple closest to `target`.

#### 🔍 Pattern Recognition
- Same as 3Sum, but track the **closest** sum rather than exact matches.

#### ⚡ Optimized Approach
**Complexity:** Time O(n²), Space O(1).
```javascript
function solveOptimal(nums, target) {
  nums.sort((a, b) => a - b);
  let best = nums[0] + nums[1] + nums[2];
  for (let i = 0; i < nums.length - 2; i++) {
    let l = i + 1, r = nums.length - 1;
    while (l < r) {
      const sum = nums[i] + nums[l] + nums[r];
      if (Math.abs(sum - target) < Math.abs(best - target)) best = sum;
      if (sum === target) return sum;
      if (sum < target) l++; else r--;
    }
  }
  return best;
}
```

#### 🧪 Walkthrough
`[-1,2,1,-4], t=1`: closest sum is 2 (−1+2+1).

#### 🔁 Variations & Follow-ups
- Return the triple itself by storing indices alongside `best`.

---

### 5. Container With Most Water
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 11

#### 📋 Problem Statement
Maximize water area between two vertical lines.

#### 🔍 Pattern Recognition
- "two ends, maximize area" → opposite ends; move the **shorter** wall inward.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(height) {
  let l = 0, r = height.length - 1, best = 0;
  while (l < r) {
    best = Math.max(best, Math.min(height[l], height[r]) * (r - l));
    if (height[l] < height[r]) l++; else r--;
  }
  return best;
}
```

#### 🧪 Walkthrough
`[1,8,6,2,5,4,8,3,7]` → max area **49**.

#### 🔁 Variations & Follow-ups
- Why move the shorter wall? Moving the taller can't increase area (width drops, height capped by the shorter).

---

### 6. Trapping Rain Water
**Difficulty:** Hard · **Asked at:** Amazon, Google, Meta · **LeetCode #:** 42

#### 📋 Problem Statement
Total water trapped between bars.

#### 🔍 Pattern Recognition
- "trapped between walls" → opposite ends tracking running `leftMax`/`rightMax`.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(h) {
  let l = 0, r = h.length - 1, lMax = 0, rMax = 0, total = 0;
  while (l < r) {
    if (h[l] < h[r]) { lMax = Math.max(lMax, h[l]); total += lMax - h[l]; l++; }
    else { rMax = Math.max(rMax, h[r]); total += rMax - h[r]; r--; }
  }
  return total;
}
```

#### 🧪 Walkthrough
`[0,1,0,2,1,0,1,3,2,1,2,1]` → **6**.

#### 🔁 Variations & Follow-ups
- Also solvable with a monotonic stack (folder 24).

---

### 7. Remove Duplicates from Sorted Array
**Difficulty:** Easy · **Asked at:** Microsoft, Amazon · **LeetCode #:** 26

#### 📋 Problem Statement
Remove duplicates in place; return the new length, keeping unique elements at the front.

#### 🔍 Pattern Recognition
- "in place dedup on sorted" → **slow write / fast read**.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(nums) {
  if (nums.length === 0) return 0;
  let w = 1;                              // first element is always kept
  for (let r = 1; r < nums.length; r++) {
    if (nums[r] !== nums[r - 1]) nums[w++] = nums[r]; // new unique value
  }
  return w;
}
```

#### 🧪 Walkthrough
`[0,0,1,1,2]` → writes 0,1,2 → length **3**, array starts `[0,1,2,...]`.

#### 🔁 Variations & Follow-ups
- Allow each value at most twice (LC 80): compare with `nums[w-2]`.

---

### 8. Remove Element
**Difficulty:** Easy · **Asked at:** Amazon · **LeetCode #:** 27

#### 📋 Problem Statement
Remove all instances of `val` in place; return the new length.

#### 🔍 Pattern Recognition
- "remove specific value in place" → slow write / fast read.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(nums, val) {
  let w = 0;
  for (let r = 0; r < nums.length; r++) {
    if (nums[r] !== val) nums[w++] = nums[r];
  }
  return w;
}
```

#### 🧪 Walkthrough
`[3,2,2,3], val=3` → writes 2,2 → length **2**.

#### 🔁 Variations & Follow-ups
- If removals are rare, swap-with-end to minimize writes.

---

### 9. Sort Colors (Dutch National Flag)
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 75

#### 📋 Problem Statement
Sort an array of 0s, 1s, 2s in place, one pass, O(1) space.

#### 🔍 Pattern Recognition
- "three categories, partition in place" → **three pointers** (low, mid, high).

#### ⚡ Optimized Approach
**Key Insight:** `low` bounds the 0s region, `high` the 2s region, `mid` scans; swap based on the value at `mid`.
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(nums) {
  let low = 0, mid = 0, high = nums.length - 1;
  while (mid <= high) {
    if (nums[mid] === 0) { [nums[low], nums[mid]] = [nums[mid], nums[low]]; low++; mid++; }
    else if (nums[mid] === 1) mid++;
    else { [nums[mid], nums[high]] = [nums[high], nums[mid]]; high--; } // don't mid++ (re-check swapped value)
  }
  return nums;
}
```

#### 🧪 Walkthrough
`[2,0,2,1,1,0]` → `[0,0,1,1,2,2]`.

#### 🔁 Variations & Follow-ups
- After swapping with `high`, don't advance `mid` — the swapped-in value is unexamined.

---

### 10. Linked List Cycle II (intro)
**Difficulty:** Medium · **Asked at:** Amazon, Microsoft · **LeetCode #:** 142

#### 📋 Problem Statement
Return the node where the cycle begins, or `null`.

#### 🔍 Pattern Recognition
- "cycle in a linked list" → **Floyd's fast & slow**; then a second walk locates the entry.

#### ⚡ Optimized Approach
**Key Insight:** after the fast/slow meeting, moving one pointer to the head and advancing both at 1× makes them meet at the cycle's start (math of equal distances).
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(head) {
  let slow = head, fast = head;
  while (fast && fast.next) {
    slow = slow.next; fast = fast.next.next;
    if (slow === fast) {                 // meeting point inside the cycle
      let p = head;
      while (p !== slow) { p = p.next; slow = slow.next; }
      return p;                          // cycle entry
    }
  }
  return null;
}
```

#### 🧪 Walkthrough
List `3→2→0→-4→(back to 2)`: slow/fast meet inside; second walk from head meets at node `2`.

#### 🔁 Variations & Follow-ups
- Just detect existence → return at the meeting point (Linked List Cycle, LC 141). Find the Duplicate Number (LC 287) maps to this on an array.

➡️ Next: [03 · Advanced & Extras](./03-advanced-and-extras.md)
