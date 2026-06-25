# Interval Problems — Concepts & Patterns

## 🧭 What are Interval Problems?

**Interval problems** deal with ranges `[start, end]` — meetings, bookings, time slots, segments —
and ask you to merge, insert, count overlaps, or schedule them. The unifying insight: **sort by a
boundary (start or end), then sweep once**, maintaining a small running state. Almost every interval
problem reduces to "sort + one pass."

```javascript
const intervals = [[1, 3], [2, 6], [8, 10]];
// Sorted by start, [1,3] and [2,6] overlap (2 ≤ 3) → merge into [1,6].
```

---

## 🖥️ How it works in memory

Intervals are usually an array of `[start, end]` pairs. Sorting reorders them (O(n log n)); the sweep
keeps O(1)–O(n) running state (last end, a heap of active ends, a counter).

```
Two intervals overlap iff one starts before the other ends:
  A = [a1, a2], B = [b1, b2]   overlap  ⇔  a1 ≤ b2  AND  b1 ≤ a2

After sorting by start, you only compare each interval to the "current" merged/active one:
  [1,3] [2,6] [8,10]
   └─ merge (2 ≤ 3) → [1,6]
                └─ disjoint (8 > 6) → start new

Sweep-line view (events): +1 at each start, −1 at each end; the running count is "active intervals".
```

**Why sorting + sweep works:** once sorted by start, you never need to look backward — an interval can
only overlap the most recent active one(s). This locality is what turns an O(n²) all-pairs comparison
into O(n log n).

---

## ⚙️ Core Operations & Complexity

| Operation | Time | Space | Why |
|-----------|------|-------|-----|
| Sort intervals | O(n log n) | O(n) | by start (or end) |
| Merge overlapping | O(n log n) | O(n) | sort + one pass |
| Insert into sorted intervals | O(n) | O(n) | already sorted → linear sweep |
| Count overlaps / min rooms | O(n log n) | O(n) | sweep events or min-heap |
| Min removals (greedy) | O(n log n) | O(1) | sort by end |
| Point-in-intervals query | O(log n) per query | O(n) | sorted + binary search |

---

## 🍎 Analogy

Interval problems are **scheduling a shared conference room**. Sort meetings by when they start, then
walk the day in order: if the next meeting begins before the current one ends, they **conflict**
(overlap); to know how many **rooms** you need, count how many meetings are happening at the busiest
moment (the max concurrent overlap). It's exactly how a receptionist reasons about bookings.

---

## 🔍 Pattern Recognition — When to Use This

### Trigger words & phrases
- "**intervals / ranges / [start, end]**" → sort + sweep.
- "**merge overlapping**" → sort by start, extend.
- "**insert** an interval" → linear merge into sorted list.
- "**meeting rooms / max concurrent / minimum resources**" → sweep events or min-heap of ends.
- "**non-overlapping / remove fewest**" → greedy sort by end.
- "**does this point/interval intersect**" → sorted + binary search.

### Problem shape signals
- Input is a list of `[start, end]` pairs (or events with times).
- You're asked to merge, count overlaps, schedule, or detect conflicts.

### Decision flowchart
```mermaid
flowchart TD
    A[Interval problem] --> B{Merge / combine overlapping?}
    B -->|Yes| C[Sort by START, extend last end]
    B -->|No| D{Count concurrent / min rooms?}
    D -->|Yes| E[Sweep events OR min-heap of end times]
    D -->|No| F{Remove fewest to make non-overlapping?}
    F -->|Yes| G[Greedy: sort by END, keep earliest finishing]
    A --> H{Insert one interval into a sorted set?}
    H -->|Yes| I[Linear sweep: before / overlap / after]
    A --> J{Repeated intersection / point queries?}
    J -->|Yes| K[Sort + binary search / interval tree]
```

> Key choice: **sort by START to merge; sort by END for greedy selection/removal.**

---

## 🧩 Core Patterns in This Topic

### 1. Merge (sort by start)
- **When:** merge overlapping intervals.
```javascript
intervals.sort((a, b) => a[0] - b[0]);
const res = [intervals[0]];
for (let i = 1; i < intervals.length; i++) {
  const last = res[res.length - 1];
  if (intervals[i][0] <= last[1]) last[1] = Math.max(last[1], intervals[i][1]);
  else res.push(intervals[i]);
}
```

### 2. Insert into Sorted Intervals
- **When:** add a new interval and merge; input already sorted → O(n) sweep (before / overlap / after).

### 3. Min Resources / Max Overlap (sweep or heap)
- **When:** meeting rooms II, max concurrent events.
- **Heap:** push end times; if the new start ≥ heap min, reuse that room (pop).
- **Sweep:** sort starts and ends separately; +1/−1 walk; track the max.

### 4. Greedy Selection (sort by end)
- **When:** max non-overlapping intervals / min removals / min arrows.
- Keep the earliest-finishing compatible interval (folder 20).

### 5. Boundary Comparison / Conflict Check
- **When:** "can attend all meetings" → sort by start, check adjacent overlaps.

### 6. Interval + Binary Search
- **When:** "minimum interval covering a query," repeated point/range queries.

---

## 🔧 JavaScript Implementation

```javascript
// --- Merge overlapping intervals ---
function merge(intervals) {
  intervals.sort((a, b) => a[0] - b[0]);
  const res = [intervals[0].slice()];
  for (let i = 1; i < intervals.length; i++) {
    const last = res[res.length - 1];
    if (intervals[i][0] <= last[1]) last[1] = Math.max(last[1], intervals[i][1]);
    else res.push(intervals[i].slice());
  }
  return res;
}

// --- Minimum meeting rooms (sweep) ---
function minMeetingRooms(intervals) {
  const starts = intervals.map(i => i[0]).sort((a, b) => a - b);
  const ends = intervals.map(i => i[1]).sort((a, b) => a - b);
  let rooms = 0, maxRooms = 0, e = 0;
  for (let s = 0; s < starts.length; s++) {
    while (ends[e] <= starts[s]) { rooms--; e++; } // a meeting ended → free a room
    rooms++;                                        // this meeting needs a room
    maxRooms = Math.max(maxRooms, rooms);
  }
  return maxRooms;
}

// --- Max non-overlapping (greedy, sort by end) ---
function maxNonOverlapping(intervals) {
  intervals.sort((a, b) => a[1] - b[1]);
  let count = 0, lastEnd = -Infinity;
  for (const [s, e] of intervals) if (s >= lastEnd) { count++; lastEnd = e; }
  return count;
}
```

---

## ⚠️ Common Mistakes & Pitfalls

1. **Sorting by the wrong boundary.** Merge → sort by **start**; greedy selection/removal → sort by
   **end**. The key *is* the algorithm.

2. **Overlap definition / touching endpoints.** Clarify whether `[1,2]` and `[2,3]` overlap (touching).
   Often they don't for "meetings" but do for "merge." Use `<=` vs `<` accordingly.

3. **Mutating input intervals you also read.** Copy with `.slice()` if you mutate `last[1]` while the
   original is needed elsewhere.

4. **Forgetting the empty/single-interval case.**

5. **Comparing only adjacent intervals after sorting by start** — fine for conflict checks, but for
   *max overlap* you need the sweep/heap (an interval can overlap several earlier ones).

6. **O(n²) all-pairs overlap** — always sort first to get O(n log n).

---

## 🔗 How This Connects to Other Topics

- **Sorting** — every interval algorithm sorts first (folder 13).
- **Greedy** — non-overlapping / min-removal is greedy (folder 20).
- **Heaps** — meeting rooms II via a min-heap of end times (folder 16).
- **Binary Search** — point/range queries on sorted intervals (folder 12).
- **Sweep line** — generalizes to 2D/skyline problems.

---

## 📚 Prerequisites

- [Sorting](../13-sorting/01-concepts-and-patterns.md).
- [Greedy](../20-greedy/01-concepts-and-patterns.md).
- [Heaps](../16-heaps-and-priority-queues/01-concepts-and-patterns.md).

➡️ Practice: [02 · Interview Questions](./02-interview-questions.md)
