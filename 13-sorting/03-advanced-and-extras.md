# Sorting — Advanced Topics & Extras

## 🚀 Advanced Patterns

### 1. Quickselect (kth element in O(n) average)
Partition like quicksort but recurse into only the side containing index k → average O(n), worst
O(n²) (use a random pivot). Solves Kth Largest Element, K Closest Points without a full sort or heap.

### 2. Counting / Radix sort (linear time)
When values are bounded integers (`0..k`), counting sort is O(n+k); radix sort chains counting sorts
digit by digit for O(d(n+k)). Use for "sort small integers," "top k frequent" (bucket by frequency).

### 3. Merge-sort-based counting (inversions)
Count Inversions, Reverse Pairs, Count of Smaller After Self — count cross-pairs during the merge
step (folder 07). O(n log n).

### 4. Custom comparators & multi-key sort
Sort by multiple keys (e.g., by frequency desc, then value asc). Because JS sort is stable, you can
sort by the secondary key first, then the primary — or combine into one comparator.

### 5. Cyclic sort (values in [1..n])
Place each value at its home index in O(n), O(1) space → find missing/duplicate numbers (folder 02).

### 6. External / k-way merge
For data too big for memory, merge sorted chunks with a heap (k-way merge) — the idea behind Merge K
Sorted Lists (folder 16).

---

## 🧠 Edge Cases to Always Check

- **Empty / single element** → already sorted.
- **All equal** → stability and partition behavior.
- **Already sorted / reverse sorted** → quicksort worst case (randomize pivot!).
- **Negative numbers / zeros** → comparator must handle them (`a - b` is fine).
- **Large numbers** → comparator subtraction overflow in other languages; in JS prefer `a - b` but beware of `Infinity`/precision for huge values.
- **Duplicate keys when stability matters** — pick a stable sort.
- **`"0"` / leading zeros** in concatenation problems (Largest Number).

---

## 🔗 Hybrid Problems

1. **3Sum / 4Sum** = Sort + Two Pointers (folder 05).
2. **Merge Intervals / Meeting Rooms** = Sort + Sweep/Heap (folders 23, 16).
3. **Kth Largest Element** = Quickselect or Heap (folder 16).
4. **Count of Smaller After Self** = Merge sort counting (folder 07).
5. **Top K Frequent** = Counting/bucket sort + HashMap (folder 04).
6. **Largest Number / Reorganize** = Custom comparator / greedy (folder 20).

---

## 🎯 Google / Meta / Amazon Specific Patterns

- **Google:** Count Inversions / Reverse Pairs (merge sort), custom comparators, "sort then greedy" proofs.
- **Meta:** Merge Intervals, Meeting Rooms II, Sort Colors — fast, clean, with edge cases.
- **Amazon:** Largest Number, K Closest Points (quickselect/heap), interval sorting — practical with complexity discussion.

---

## ⏱️ Time Management in Interviews

- **Clarify (1 min):** value range (counting sort?), stability needed, can I use the built-in?
- **Default to the built-in** `sort((a,b)=>a-b)` unless asked to implement — spend time on the *surrounding* logic.
- **Recognize "sort as a step"** — say "I'll sort first, which lets me two-pointer / sweep in O(n)."
- **Mention quickselect** when only the kth element is needed (avoid full O(n log n) sort).
- **Test:** empty, all-equal, already-sorted, negatives.

**Say out loud:** "JS's sort is O(n log n) and stable; I just need a comparator returning `a - b`."

---

## 📝 Template to Memorize

**Sort + sweep (intervals) and custom comparator:**
```javascript
// interval merge sweep
intervals.sort((a, b) => a[0] - b[0]);
const res = [intervals[0]];
for (let i = 1; i < intervals.length; i++) {
  const last = res[res.length - 1];
  if (intervals[i][0] <= last[1]) last[1] = Math.max(last[1], intervals[i][1]);
  else res.push(intervals[i]);
}

// merge step (the core of merge sort)
function merge(a, b) {
  const out = []; let i = 0, j = 0;
  while (i < a.length && j < b.length) out.push(a[i] <= b[j] ? a[i++] : b[j++]);
  return out.concat(a.slice(i)).concat(b.slice(j));
}
```

---

## 🔄 Similar Topics — How to Distinguish

| Goal | Sort? | Use instead | Why |
|------|-------|-------------|-----|
| full ordering, general data | ✅ built-in O(n log n) | — | simplest correct choice |
| only the **kth** element | ⚠️ | **quickselect O(n)** / heap | full sort is overkill |
| **top k** of many | ⚠️ | **heap O(n log k)** / bucket | partial order suffices |
| bounded small integers | ✅ **counting/radix O(n)** | comparison sort | beats the n log n floor |
| streaming / can't fit in memory | ❌ in-memory sort | **external/k-way merge (heap)** | data too large |
| just "is there a duplicate/overlap" | ⚠️ | **hashset** (O(n)) | avoids the sort |

> Rule: **need full order → built-in sort; kth/top-k → quickselect/heap; small int range → counting/radix; sorting often unlocks two pointers, binary search, and interval sweeps.**

➡️ Next module: [14 · Trees](../14-trees/01-concepts-and-patterns.md)
