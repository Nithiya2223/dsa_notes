# Heaps & Priority Queues — Advanced Topics & Extras

## 🚀 Advanced Patterns

### 1. Two Heaps (balance / median)
A max-heap (lower half) + min-heap (upper half), kept balanced, gives O(1) median and O(log n)
inserts. Generalizes to "IPO" (LC 502) and sliding window median.

### 2. K-Way Merge
Min-heap holding one element per source; pop the global min, push its successor. Powers Merge K
Sorted Lists, Smallest Range Covering Elements from K Lists, Kth Smallest in a Sorted Matrix,
Ugly Number II.

### 3. Heap + lazy deletion
Heaps can't delete arbitrary elements in O(log n). Trick: mark items stale and **skip them when they
surface at the top** (used in sliding-window median, Dijkstra with stale distances).

### 4. Build-heap in O(n)
Heapifying n elements bottom-up is O(n), not O(n log n) — the cost is dominated by the many shallow
nodes. Useful for "find kth" when you have all data upfront.

### 5. Indexed / decrease-key heap (Dijkstra, Prim)
Graph algorithms need to lower a node's key; either use lazy deletion or an indexed heap that tracks
positions for O(log n) decrease-key (folder 18).

### 6. Heap vs Quickselect for kth
Quickselect: O(n) average, in-place, but O(n²) worst and destroys order. Heap: O(n log k), streaming-
friendly, stable memory. Choose based on streaming vs one-shot.

---

## 🧠 Edge Cases to Always Check

- **Empty heap** pop/peek → guard with size checks.
- **k > n** for top-k → return all, or clarify.
- **Duplicates** — heaps handle them fine; just be clear on "kth largest" vs "kth distinct."
- **Even vs odd count** in two-heap median.
- **Comparator stability** — heaps aren't stable; if ties need ordering, encode a tiebreaker in the key.
- **Squared distance** for k-closest (avoid `sqrt`, avoid float error).
- **Impossible cases** (reorganize string when a char exceeds ⌈n/2⌉) → return "".

---

## 🔗 Hybrid Problems

1. **Top K Frequent** = Heap + HashMap (folder 04).
2. **Merge K Sorted Lists** = Heap + Linked Lists (folder 08).
3. **Dijkstra / Prim** = Heap + Graphs (folder 18).
4. **Find Median from Stream** = Two Heaps (balance).
5. **Task Scheduler / Reorganize String** = Heap + Greedy (folder 20).
6. **Kth Smallest in Sorted Matrix** = Heap or Binary Search on value (folder 12).

---

## 🎯 Google / Meta / Amazon Specific Patterns

- **Google:** Find Median from Data Stream, Merge K Lists, Smallest Range, Kth Smallest in Matrix — two-heap and k-way merge mastery.
- **Meta:** Kth Largest, Top K Frequent, K Closest Points — size-k heap, fast.
- **Amazon:** Task Scheduler, K Closest, Reorganize String, Merge K Lists — heap + greedy, with the JS "no built-in heap" reality.

---

## ⏱️ Time Management in Interviews

- **Clarify (1 min):** is data streaming or all-at-once? do we need kth, top-k, or median? are duplicates counted?
- **Mention JS has no built-in heap** and either implement a compact one or say you'd use a library; don't fake `PriorityQueue`.
- **Pick the right heap type out loud:** "k largest → min-heap of size k, so I evict the smallest and the root is the answer."
- **Consider quickselect** if it's a one-shot kth (O(n) average) and mention the tradeoff.
- **Test:** empty, k>n, all equal.

---

## 📝 Template to Memorize

**Size-k heap for top-k / kth:**
```javascript
const heap = new Heap((a, b) => a - b);   // MIN-heap for k LARGEST
for (const x of nums) {
  heap.push(x);
  if (heap.size() > k) heap.pop();         // evict the smallest
}
return heap.peek();                        // kth largest
```

**Two heaps for median:**
```javascript
low = maxHeap; high = minHeap;
add(x): low.push(x); high.push(low.pop());
        if (high.size() > low.size()) low.push(high.pop());
median(): low.size() > high.size() ? low.peek() : (low.peek()+high.peek())/2;
```

---

## 🔄 Similar Topics — How to Distinguish

| Need | Heap? | Use instead | Why |
|------|-------|-------------|-----|
| repeatedly get min/max of a changing set | ✅ heap | sorted array | O(log n) insert vs O(n) |
| **fully sorted** iteration | ❌ | **BST in-order / sort** | heap isn't fully ordered |
| one-shot kth element | ⚠️ | **quickselect O(n)** | heap is O(n log k) |
| top-k of a stream | ✅ size-k heap | sort | can't sort a stream |
| shortest path (weighted) | ✅ min-heap | BFS | Dijkstra needs priority |
| window max/min | ❌ usually | **monotonic deque** | deque is O(n) total |

> Rule: **need the extremum repeatedly / streaming top-k / median / k-way merge → heap; need full order → sort/BST; one-shot kth → quickselect; window extrema → monotonic deque.**

➡️ Next module: [17 · Tries](../17-tries/01-concepts-and-patterns.md)
