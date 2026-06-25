# Binary Search — Advanced Topics & Extras

## 🚀 Advanced Patterns

### 1. Binary Search on the Answer (the big one)
Whenever you can write a **monotonic** `feasible(x)` ("if x works, every larger/smaller x also
works"), binary search the boundary x. Powers Koko Eating Bananas, Split Array Largest Sum, Capacity
to Ship Packages, Minimum Days for Bouquets, Aggressive Cows, "minimize the maximum / maximize the
minimum." The `feasible` check is usually a greedy simulation.

### 2. Lower/Upper bound as building blocks
`lowerBound` and `upperBound` solve count-occurrences, first/last position, insertion point, and
"how many ≤ x." Memorize both with the `lo < hi`, `hi = mid` (exclusive) convention.

### 3. Binary search on a real-valued answer (epsilon loop)
For continuous answers (e.g., "minimize max distance"), loop `while (hi - lo > 1e-6)` instead of
integer convergence. Used in "Divide chocolate," geometry problems.

### 4. Rotated/modified invariants
Search/min in rotated arrays, find rotation count, peak finding — all keep a modified invariant about
which half is sorted or which direction is "uphill."

### 5. Search in implicit/streamed space
Binary search over a function or an infinite/implicit sorted stream (e.g., "first bad version,"
"search in a sorted array of unknown size" by exponentially probing then binary searching).

### 6. Matrix / 2D variations
Fully-sorted matrix → flatten (O(log mn)); row/col-sorted matrix → staircase from a corner (O(m+n));
"Kth smallest in a sorted matrix" → binary search on the value range + counting.

---

## 🧠 Edge Cases to Always Check

- **Empty array** → return -1 / insertion 0.
- **Single element / two elements** — boundary updates surface bugs here.
- **Target smaller than all / larger than all** — bounds behavior.
- **Duplicates** — affects first/last position and rotated search worst case.
- **Loop termination** — `lo <= hi` (exact) vs `lo < hi` (boundary); ensure the range strictly shrinks.
- **Midpoint** — `lo + ((hi - lo) >> 1)` to avoid overflow/bias.
- **Answer-space bounds** — set `lo`/`hi` to the true min/max possible answers (e.g., max element vs total sum).

---

## 🔗 Hybrid Problems

1. **Koko / Split Array / Ship Packages** = Binary Search + Greedy feasibility (folder 20).
2. **Median of Two Sorted Arrays** = Binary Search + partition math.
3. **Kth Smallest in Sorted Matrix** = Binary Search on value + counting (folder 16 alt with heap).
4. **Search in Rotated Array** = Binary Search + invariant reasoning (folder 02).
5. **Time-Based KV Store** = Binary Search (upper bound) + HashMap (folder 04).
6. **First Bad Version** = Binary Search on a predicate (API calls).

---

## 🎯 Google / Meta / Amazon Specific Patterns

- **Google:** Median of Two Sorted Arrays, Split Array Largest Sum, Kth Smallest in Matrix — "binary search on answer" and partition reasoning; expects tight bounds & proofs.
- **Meta:** Search in Rotated Sorted Array, First/Last Position, Find Peak — clean boundary handling.
- **Amazon:** Koko Eating Bananas, Search a 2D Matrix, Capacity to Ship Packages — answer-space search with a greedy check.

---

## ⏱️ Time Management in Interviews

- **Clarify (1 min):** is the data sorted? duplicates? are we finding exact, first/last, or an optimum value?
- **Spot "binary search on answer":** if the problem says "minimize the maximum / smallest k such that…," define `feasible(x)` and confirm monotonicity out loud.
- **Pick the template:** exact (`lo<=hi`) vs boundary (`lo<hi`, `hi=mid`).
- **Test tiny cases** (0/1/2 elements) to catch off-by-one and infinite loops.

**Say out loud:** "feasible(x) is monotonic — if speed x finishes in time, any faster speed does too — so I can binary search the smallest x."

---

## 📝 Template to Memorize

**Boundary search (lower bound) — adapt for everything:**
```javascript
let lo = 0, hi = n;                 // hi exclusive
while (lo < hi) {
  const mid = lo + ((hi - lo) >> 1);
  if (condition(mid)) hi = mid;     // mid satisfies → answer is mid or left
  else lo = mid + 1;                // mid fails → answer is to the right
}
return lo;                          // first index/value satisfying the condition
```

**Answer-space search:** set `lo`/`hi` to min/max possible answers, let `condition = feasible`.

---

## 🔄 Similar Topics — How to Distinguish

| Situation | Binary Search? | Use instead | Why |
|-----------|----------------|-------------|-----|
| sorted array, find/first/last | ✅ | linear scan | O(log n) beats O(n) |
| "minimize max / smallest x s.t. f(x)" monotonic | ✅ **on answer** | DP/greedy alone | bisect the numeric range |
| unsorted, find any/all | ❌ | **hashmap / scan** | no order to exploit |
| pair sum in sorted array | ⚠️ | **two pointers** | O(n) one pass, simpler |
| many dynamic updates + queries | ❌ static | **segment/Fenwick tree** | binary search assumes static order |

> Rule: **sorted + search → binary search; "minimize the max / smallest feasible x" (monotonic) → binary search on the answer; unsorted → hashmap/scan; pair-in-sorted → two pointers.**

➡️ Next module: [13 · Sorting](../13-sorting/01-concepts-and-patterns.md)
