# Sorting — Interview Questions

## 📊 Problem Difficulty Map

| # | Problem | Difficulty | Companies | Pattern Used |
|---|---------|------------|-----------|--------------|
| 1 | Sort Colors (Dutch National Flag) | Medium | Amazon, Meta | 3-way partition |
| 2 | Merge Intervals | Medium | Google, Meta, Amazon | Sort + sweep |
| 3 | Insert Interval | Medium | Google, LinkedIn | Sweep |
| 4 | Largest Number | Medium | Amazon, Microsoft | Custom comparator |
| 5 | Meeting Rooms | Easy | Amazon, Meta | Sort + adjacency |
| 6 | Meeting Rooms II | Medium | Amazon, Google | Sort + heap / sweep |
| 7 | Non-overlapping Intervals | Medium | Amazon, Google | Greedy sort by end |
| 8 | Wiggle Sort | Medium | Amazon, Google | Pairwise swap |

---

## Problems

---

### 1. Sort Colors (Dutch National Flag)
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 75

#### 📋 Problem Statement
Sort an array of 0s/1s/2s in place, one pass, O(1) space.

#### 🔍 Pattern Recognition
- "3 categories, in place, one pass" → **Dutch National Flag** three-pointer partition.

#### 🐌 Brute Force
Counting sort: count each, overwrite → two passes, O(n).

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(nums) {
  let low = 0, mid = 0, high = nums.length - 1;
  while (mid <= high) {
    if (nums[mid] === 0) { [nums[low], nums[mid]] = [nums[mid], nums[low]]; low++; mid++; }
    else if (nums[mid] === 1) mid++;
    else { [nums[mid], nums[high]] = [nums[high], nums[mid]]; high--; } // re-check swapped value
  }
  return nums;
}
```

#### 🧪 Walkthrough
`[2,0,2,1,1,0]` → `[0,0,1,1,2,2]`.

#### 🔁 Variations & Follow-ups
- Generalizes to partitioning around a pivot (quicksort).

---

### 2. Merge Intervals
**Difficulty:** Medium · **Asked at:** Google, Meta, Amazon · **LeetCode #:** 56

#### 📋 Problem Statement
Merge all overlapping intervals.

#### 🔍 Pattern Recognition
- "merge overlaps" → **sort by start**, then sweep merging when `start ≤ lastEnd`.

#### ⚡ Optimized Approach
**Complexity:** Time O(n log n), Space O(n).
```javascript
function solveOptimal(intervals) {
  intervals.sort((a, b) => a[0] - b[0]);
  const res = [intervals[0]];
  for (let i = 1; i < intervals.length; i++) {
    const last = res[res.length - 1];
    if (intervals[i][0] <= last[1]) last[1] = Math.max(last[1], intervals[i][1]);
    else res.push(intervals[i]);
  }
  return res;
}
```

#### 🧪 Walkthrough
`[[1,3],[2,6],[8,10]]` → `[[1,6],[8,10]]`.

#### 🔁 Variations & Follow-ups
- Deeper interval coverage in folder 23.

---

### 3. Insert Interval
**Difficulty:** Medium · **Asked at:** Google, LinkedIn · **LeetCode #:** 57

#### 📋 Problem Statement
Insert a new interval into a sorted, non-overlapping list and merge as needed.

#### 🔍 Pattern Recognition
- "insert + merge into already-sorted intervals" → single linear **sweep** (no re-sort needed).

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(n).
```javascript
function solveOptimal(intervals, newInterval) {
  const res = [];
  let i = 0, n = intervals.length;
  while (i < n && intervals[i][1] < newInterval[0]) res.push(intervals[i++]); // before
  while (i < n && intervals[i][0] <= newInterval[1]) {                        // overlapping
    newInterval[0] = Math.min(newInterval[0], intervals[i][0]);
    newInterval[1] = Math.max(newInterval[1], intervals[i][1]);
    i++;
  }
  res.push(newInterval);
  while (i < n) res.push(intervals[i++]);                                     // after
  return res;
}
```

#### 🧪 Walkthrough
`[[1,3],[6,9]]`, insert `[2,5]` → `[[1,5],[6,9]]`.

#### 🔁 Variations & Follow-ups
- Already sorted → O(n); no sorting step required.

---

### 4. Largest Number
**Difficulty:** Medium · **Asked at:** Amazon, Microsoft · **LeetCode #:** 179

#### 📋 Problem Statement
Arrange numbers to form the largest possible concatenated number.

#### 🔍 Pattern Recognition
- "order to maximize concatenation" → **custom comparator** on string concatenation.

#### ⚡ Optimized Approach
**Key Insight:** sort so that `a+b > b+a` (string compare) puts the better-leading number first.
**Complexity:** Time O(n log n · L), Space O(n).
```javascript
function solveOptimal(nums) {
  const strs = nums.map(String);
  strs.sort((a, b) => (b + a).localeCompare(a + b)); // put a first if a+b > b+a
  if (strs[0] === '0') return '0';                    // all zeros edge case
  return strs.join('');
}
```

#### 🧪 Walkthrough
`[3,30,34,5,9]` → sort to `9,5,34,3,30` → `"9534330"`.

#### 🔁 Variations & Follow-ups
- The `"0"` check handles inputs like `[0,0]` → `"0"`, not `"00"`.

---

### 5. Meeting Rooms
**Difficulty:** Easy · **Asked at:** Amazon, Meta · **LeetCode #:** 252

#### 📋 Problem Statement
Can a person attend all meetings (no overlaps)?

#### 🔍 Pattern Recognition
- "any overlap?" → **sort by start**, check adjacent pairs.

#### ⚡ Optimized Approach
**Complexity:** Time O(n log n), Space O(1).
```javascript
function solveOptimal(intervals) {
  intervals.sort((a, b) => a[0] - b[0]);
  for (let i = 1; i < intervals.length; i++)
    if (intervals[i][0] < intervals[i - 1][1]) return false; // overlap
  return true;
}
```

#### 🧪 Walkthrough
`[[0,30],[5,10]]` → 5 < 30 → overlap → false.

#### 🔁 Variations & Follow-ups
- Count rooms needed → Meeting Rooms II.

---

### 6. Meeting Rooms II
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 253

#### 📋 Problem Statement
Minimum number of conference rooms needed.

#### 🔍 Pattern Recognition
- "max concurrent intervals" → **min-heap of end times**, or a sweep of separated start/end events.

#### ⚡ Optimized Approach (sweep)
**Key Insight:** sort starts and ends separately; walk through time counting active meetings; track the max.
**Complexity:** Time O(n log n), Space O(n).
```javascript
function solveOptimal(intervals) {
  const starts = intervals.map(i => i[0]).sort((a, b) => a - b);
  const ends = intervals.map(i => i[1]).sort((a, b) => a - b);
  let rooms = 0, maxRooms = 0, e = 0;
  for (let s = 0; s < starts.length; s++) {
    while (ends[e] <= starts[s]) { rooms--; e++; } // a meeting freed a room
    rooms++;                                        // this meeting takes a room
    maxRooms = Math.max(maxRooms, rooms);
  }
  return maxRooms;
}
```

#### 🧪 Walkthrough
`[[0,30],[5,10],[15,20]]` → max 2 concurrent → **2** rooms.

#### 🔁 Variations & Follow-ups
- Min-heap variant: push end times, pop when a room frees (folder 16).

---

### 7. Non-overlapping Intervals
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 435

#### 📋 Problem Statement
Minimum number of intervals to remove so the rest don't overlap.

#### 🔍 Pattern Recognition
- "remove fewest to make disjoint" → **greedy: sort by end**, keep the earliest-ending compatible interval.

#### ⚡ Optimized Approach
**Key Insight:** always keep the interval that ends earliest — it leaves the most room for the rest.
**Complexity:** Time O(n log n), Space O(1).
```javascript
function solveOptimal(intervals) {
  intervals.sort((a, b) => a[1] - b[1]);   // sort by END
  let prevEnd = -Infinity, removed = 0;
  for (const [start, end] of intervals) {
    if (start >= prevEnd) prevEnd = end;    // keep it
    else removed++;                          // overlaps → remove it
  }
  return removed;
}
```

#### 🧪 Walkthrough
`[[1,2],[2,3],[3,4],[1,3]]` → remove `[1,3]` → **1**.

#### 🔁 Variations & Follow-ups
- Equivalent to "max non-overlapping intervals" (activity selection) (folder 20).

---

### 8. Wiggle Sort
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 280

#### 📋 Problem Statement
Reorder so `nums[0] ≤ nums[1] ≥ nums[2] ≤ nums[3]…`.

#### 🔍 Pattern Recognition
- "alternating up/down" → a **single greedy pass swapping** adjacent out-of-order pairs.

#### ⚡ Optimized Approach
**Key Insight:** at even i ensure `nums[i] ≤ nums[i+1]`; at odd i ensure `nums[i] ≥ nums[i+1]`; swap if violated.
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(nums) {
  for (let i = 0; i < nums.length - 1; i++) {
    if ((i % 2 === 0 && nums[i] > nums[i + 1]) ||
        (i % 2 === 1 && nums[i] < nums[i + 1])) {
      [nums[i], nums[i + 1]] = [nums[i + 1], nums[i]];
    }
  }
  return nums;
}
```

#### 🧪 Walkthrough
`[3,5,2,1,6,4]` → e.g. `[3,5,1,6,2,4]` (a valid wiggle).

#### 🔁 Variations & Follow-ups
- Wiggle Sort II (LC 324, strict `<`/`>` with duplicates) needs sort + interleave from the middle.

➡️ Next: [03 · Advanced & Extras](./03-advanced-and-extras.md)
