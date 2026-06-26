# Interval Problems — Advanced Topics & Extras

## 🚀 Advanced Patterns

### 1. Sweep line (event-based)
Convert each interval into two events: `+1` at start, `−1` at end. Sort all events; a running counter
gives the number of active intervals at every point. This generalizes Meeting Rooms II, "max
concurrent," and **The Skyline Problem** (with a heap of heights).

### 2. Offline queries + heap
"Minimum Interval to Include Each Query" processes queries in sorted order, feeding intervals into a
size-keyed heap. The **offline** trick (sort queries first) turns hard live queries into a clean sweep.

### 3. Two-pointer interval intersection
Interval List Intersections (LC 986): walk two sorted lists; the overlap of the current pair is
`[max(starts), min(ends)]`; advance the one that ends first.

### 4. Greedy by end (activity selection)
Max non-overlapping intervals / min removals / min arrows — sort by end, keep earliest-finishing.
Classic exchange-argument greedy (folder 20).

### 5. Interval / segment trees (dynamic queries)
For repeated "stab" queries (which intervals contain point x) or range updates with online queries,
an interval tree or segment tree gives O(log n) per query. Use when intervals/queries arrive live.

### 6. Difference array for range increments
"Car Pooling," "Corporate Flight Bookings" — treat intervals as `+v at start, −v at end+1`, then
prefix-sum to get per-point totals in O(n) (folder 07).

---

## 🧠 Edge Cases to Always Check

- **Touching endpoints** — does `[1,2]` overlap `[2,3]`? Clarify; choose `<` vs `<=`.
- **Empty list / single interval**.
- **Fully nested intervals** (`[1,10]` contains `[2,3]`) — merge/overlap still correct?
- **Identical intervals / duplicate starts** — tie-breaking in sorts.
- **Unsorted input** — always sort first (don't assume order).
- **Mutating shared interval objects** while reading — copy if needed.
- **Negative or zero-length intervals** if the problem allows them.

---

## 🔗 Hybrid Problems

1. **Meeting Rooms II** = Intervals + Heap / Sweep (folders 16, 13).
2. **Non-overlapping Intervals / Min Arrows** = Intervals + Greedy (folder 20).
3. **Minimum Interval to Include Query** = Intervals + Heap + offline sorting.
4. **Car Pooling** = Intervals + Difference array / Prefix sum (folder 07).
5. **The Skyline Problem** = Sweep line + Heap.
6. **Employee Free Time** = Merge intervals across multiple lists + heap.

---

## 🎯 Google / Meta / Amazon Specific Patterns

- **Google:** Skyline, Minimum Interval to Include Query, sweep-line problems — heap + offline processing.
- **Meta:** Merge Intervals, Meeting Rooms I/II, Insert Interval — the staples, solved fast and clean.
- **Amazon:** Meeting Rooms II, Non-overlapping Intervals, Merge Intervals, Car Pooling — sort + sweep/heap with edge cases.

---

## ⏱️ Time Management in Interviews

- **Clarify (1 min):** do touching endpoints overlap? is the input sorted? are intervals mutable?
- **State the sort key out loud:** "Merge → sort by start; greedy selection → sort by end; max concurrent → sweep or heap of ends."
- **Pick sweep vs heap** for concurrency based on what's cleaner to explain.
- **Test:** empty, single, nested, touching endpoints, duplicates.

**Say out loud:** "I'll sort by start and merge whenever the next interval begins at or before the current end — that's the whole algorithm in O(n log n)."

---

## 📝 Template to Memorize

**Merge (sort by start):**
```javascript
intervals.sort((a, b) => a[0] - b[0]);
const res = [intervals[0].slice()];
for (let i = 1; i < intervals.length; i++) {
  const last = res[res.length - 1];
  if (intervals[i][0] <= last[1]) last[1] = Math.max(last[1], intervals[i][1]);
  else res.push(intervals[i].slice());
}
```

**Max concurrency (min-heap of ends, sort by start):**
```javascript
intervals.sort((a, b) => a[0] - b[0]);
const heap = new Heap((a, b) => a - b);
for (const [s, e] of intervals) { if (heap.size() && heap.peek() <= s) heap.pop(); heap.push(e); }
return heap.size();
```

---

## 🔄 Similar Topics — How to Distinguish

| Goal | Sort key / tool | Why |
|------|-----------------|-----|
| merge / combine overlaps | sort by **start** | overlaps are adjacent after sorting |
| max non-overlapping / min removals / min arrows | sort by **end** (greedy) | earliest finish leaves most room |
| max concurrent / min rooms | **sweep events** or **min-heap of ends** | track active count |
| smallest interval per query | sort + **min-heap** (offline) | feed intervals as queries advance |
| range increments then read | **difference array** (folder 07) | O(n) batch updates |
| live stabbing/range queries | **interval/segment tree** | O(log n) online |

> Rule: **merge → sort by start; greedy selection → sort by end; concurrency → sweep/heap; per-query smallest → offline sort + heap; batch range updates → difference array.**

➡️ Next module: [24 · Monotonic Stack & Queue](../24-monotonic-stack-and-queue/01-concepts-and-patterns.md)
