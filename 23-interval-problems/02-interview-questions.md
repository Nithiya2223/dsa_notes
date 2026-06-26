# Interval Problems — Interview Questions

## 📊 Problem Difficulty Map

| # | Problem | Difficulty | Companies | Pattern Used |
|---|---------|------------|-----------|--------------|
| 1 | Meeting Rooms | Easy | Amazon, Meta | Sort + adjacency |
| 2 | Meeting Rooms II | Medium | Amazon, Google | Min-heap / sweep |
| 3 | Merge Intervals | Medium | Google, Meta, Amazon | Sort by start + merge |
| 4 | Insert Interval | Medium | Google, LinkedIn | Linear sweep |
| 5 | Non-overlapping Intervals | Medium | Amazon, Google | Greedy by end |
| 6 | Minimum Interval to Include Each Query | Hard | Amazon, Google | Sort + min-heap |

---

## Problems

---

### 1. Meeting Rooms
**Difficulty:** Easy · **Asked at:** Amazon, Meta · **LeetCode #:** 252

#### 📋 Problem Statement
Can a person attend all meetings (no two overlap)?

#### 🔍 Pattern Recognition
- "any conflict?" → sort by **start**, check adjacent pairs.

#### ⚡ Optimized Approach — Time O(n log n), Space O(1)
```javascript
function solveOptimal(intervals) {
  intervals.sort((a, b) => a[0] - b[0]);
  for (let i = 1; i < intervals.length; i++)
    if (intervals[i][0] < intervals[i - 1][1]) return false; // starts before previous ends
  return true;
}
```

#### 🧪 Walkthrough
`[[0,30],[5,10],[15,20]]` → 5 < 30 → overlap → false.

#### 🔁 Variations & Follow-ups
- Count rooms needed → problem 2.

---

### 2. Meeting Rooms II
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 253

#### 📋 Problem Statement
Minimum number of rooms required.

#### 🔍 Pattern Recognition
- "max concurrent meetings" → **min-heap of end times** (or split start/end sweep).

#### ⚡ Optimized Approach (min-heap) — Time O(n log n), Space O(n)
**Key Insight:** sort by start; the heap holds end times of ongoing meetings. If the earliest-ending meeting is over before the next starts, reuse its room.
```javascript
function solveOptimal(intervals) {
  intervals.sort((a, b) => a[0] - b[0]);
  const heap = new Heap((a, b) => a - b);   // min-heap of end times
  for (const [start, end] of intervals) {
    if (heap.size() && heap.peek() <= start) heap.pop(); // a room freed up
    heap.push(end);
  }
  return heap.size();                        // rooms in use at the peak
}
```

#### 🧪 Walkthrough
`[[0,30],[5,10],[15,20]]` → heap grows to 2 (the [0,30] overlaps the others) → **2**.

#### 🔁 Variations & Follow-ups
- Sweep version (sort starts/ends separately) avoids the heap (folder 13).

---

### 3. Merge Intervals
**Difficulty:** Medium · **Asked at:** Google, Meta, Amazon · **LeetCode #:** 56

#### 📋 Problem Statement
Merge all overlapping intervals.

#### 🔍 Pattern Recognition
- "merge overlaps" → sort by **start**, extend the last when `start ≤ lastEnd`.

#### ⚡ Optimized Approach — Time O(n log n), Space O(n)
```javascript
function solveOptimal(intervals) {
  intervals.sort((a, b) => a[0] - b[0]);
  const res = [intervals[0].slice()];
  for (let i = 1; i < intervals.length; i++) {
    const last = res[res.length - 1];
    if (intervals[i][0] <= last[1]) last[1] = Math.max(last[1], intervals[i][1]);
    else res.push(intervals[i].slice());
  }
  return res;
}
```

#### 🧪 Walkthrough
`[[1,3],[2,6],[8,10],[15,18]]` → `[[1,6],[8,10],[15,18]]`.

#### 🔁 Variations & Follow-ups
- Interval list intersections (LC 986) walks two sorted lists with two pointers.

---

### 4. Insert Interval
**Difficulty:** Medium · **Asked at:** Google, LinkedIn · **LeetCode #:** 57

#### 📋 Problem Statement
Insert a new interval into a sorted, non-overlapping list and merge as needed.

#### 🔍 Pattern Recognition
- "insert + merge into sorted intervals" → linear **sweep** in three phases (before / overlap / after).

#### ⚡ Optimized Approach — Time O(n), Space O(n)
```javascript
function solveOptimal(intervals, newInterval) {
  const res = [];
  let i = 0, n = intervals.length;
  while (i < n && intervals[i][1] < newInterval[0]) res.push(intervals[i++]); // ends before new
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
- No sort needed since the input is already sorted → O(n).

---

### 5. Non-overlapping Intervals
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 435

#### 📋 Problem Statement
Minimum number of intervals to remove so the rest are non-overlapping.

#### 🔍 Pattern Recognition
- "remove fewest to make disjoint" → **greedy, sort by END**, keep earliest-finishing.

#### ⚡ Optimized Approach — Time O(n log n), Space O(1)
```javascript
function solveOptimal(intervals) {
  intervals.sort((a, b) => a[1] - b[1]); // sort by END
  let prevEnd = -Infinity, removed = 0;
  for (const [start, end] of intervals) {
    if (start >= prevEnd) prevEnd = end; // keep
    else removed++;                       // overlaps → remove
  }
  return removed;
}
```

#### 🧪 Walkthrough
`[[1,2],[2,3],[3,4],[1,3]]` → remove `[1,3]` → **1**.

#### 🔁 Variations & Follow-ups
- Same greedy as Minimum Number of Arrows to Burst Balloons (LC 452).

---

### 6. Minimum Interval to Include Each Query
**Difficulty:** Hard · **Asked at:** Amazon, Google · **LeetCode #:** 1851

#### 📋 Problem Statement
For each query `q`, find the size of the **smallest** interval `[l, r]` with `l ≤ q ≤ r`; -1 if none.

#### 🔍 Pattern Recognition
- "smallest interval covering each query" → **sort queries + intervals**, use a **min-heap** keyed by interval size, adding intervals as queries advance.

#### ⚡ Optimized Approach — Time O((n+q) log(n+q)), Space O(n)
**Key Insight:** process queries in increasing order; add all intervals that have started; pop intervals that ended before the query; the heap min (by size) answers the query.
```javascript
function solveOptimal(intervals, queries) {
  intervals.sort((a, b) => a[0] - b[0]);
  const sortedQ = queries.map((q, i) => [q, i]).sort((a, b) => a[0] - b[0]);
  const heap = new Heap((a, b) => a[0] - b[0]); // [size, end]
  const res = new Array(queries.length).fill(-1);
  let i = 0;
  for (const [q, idx] of sortedQ) {
    while (i < intervals.length && intervals[i][0] <= q) {       // intervals that have started
      const [l, r] = intervals[i++];
      heap.push([r - l + 1, r]);
    }
    while (heap.size() && heap.peek()[1] < q) heap.pop();        // drop intervals that ended
    res[idx] = heap.size() ? heap.peek()[0] : -1;                // smallest covering interval
  }
  return res;
}
```

#### 🧪 Walkthrough
intervals `[[1,4],[2,4],[3,6],[4,4]]`, queries `[2,3,4,5]` → `[3,3,1,4]`.

#### 🔁 Variations & Follow-ups
- Offline processing (sort queries) + heap is the key technique; live queries would need an interval/segment tree.

➡️ Next: [03 · Advanced & Extras](./03-advanced-and-extras.md)
