# Two Pointers — Advanced Topics & Extras

## 🚀 Advanced Patterns

### 1. Floyd's Cycle Detection — the full picture
Beyond "is there a cycle," Floyd's finds the **cycle entry** and **cycle length**. The math: if the
distance head→entry is `a` and the meeting point is `b` into the cycle of length `c`, then
`a = (k·c) − b`, so walking `a` steps from head and from the meeting point lands both at the entry.
Used in *Linked List Cycle II* and *Find the Duplicate Number* (treat indices as next-pointers).

### 2. Three-way partition (Dutch National Flag)
Generalizes to "partition around a pivot" used inside quicksort and in *Sort Colors*. Maintain
`<pivot`, `==pivot`, `>pivot` regions in one pass.

### 3. Two pointers on two arrays (merge / intersection)
Merge Sorted Array (fill from the back to avoid overwrites), Intersection of Two Sorted Arrays,
Merge Two Sorted Lists. Advance the pointer at the smaller value.
```javascript
// Merge nums2 into nums1 (which has trailing space) — fill from the back
function merge(nums1, m, nums2, n) {
  let i = m - 1, j = n - 1, k = m + n - 1;
  while (j >= 0) {
    if (i >= 0 && nums1[i] > nums2[j]) nums1[k--] = nums1[i--];
    else nums1[k--] = nums2[j--];
  }
}
```

### 4. Opposite ends with a greedy invariant
Container With Most Water / Trapping Rain Water rely on a proof that moving a specific pointer can't
lose the optimum. Be ready to *justify* the move, not just code it.

### 5. Fast pointer head-start (nth from end)
Advance `fast` by `n` first, then move both until `fast` hits the end — `slow` lands on the nth node
from the end in a single pass.

---

## 🧠 Edge Cases to Always Check

- **Empty / single element** — `l < r` loops won't execute (often correct, but confirm).
- **All duplicates** — 3Sum dedup, dedup-in-place boundaries.
- **Two pointers crossing** — ensure you stop at `l < r` (or `l <= r` only when comparing single elements is valid).
- **Linked list:** null head, single node, cycle of length 1 (self-loop).
- **Even vs odd length** — "middle of list": decide first vs second middle (`fast`/`fast.next` start).
- **Negative numbers** — sum-based moves still work on sorted data including negatives.
- **Not sorted** — opposite-ends sum logic is invalid; sort or switch to hashmap.

---

## 🔗 Hybrid Problems

1. **3Sum / 4Sum** = Sorting + Two Pointers (fix + converge).
2. **Sort Colors** = Two Pointers + Partitioning (quicksort building block).
3. **Find the Duplicate Number** = Two Pointers (Floyd) applied to array-as-linked-list.
4. **Trapping Rain Water** = Two Pointers *or* Monotonic Stack (folder 24).
5. **Palindrome Linked List** = Fast/Slow (find middle) + reverse second half (folder 08).
6. **Sliding Window** problems are same-direction two pointers with a window invariant (folder 06).

---

## 🎯 Google / Meta / Amazon Specific Patterns

- **Google:** Trapping Rain Water, Container With Most Water — expects you to *prove* why the greedy pointer move is correct.
- **Meta:** Valid Palindrome, 3Sum, Sort Colors — clean dedup and partition logic, fast.
- **Amazon:** Two Sum II, Merge Sorted Array, Remove Duplicates, linked-list fast/slow — practical, edge-case-heavy.

---

## ⏱️ Time Management in Interviews

- **Clarify (1 min):** is the input sorted? in-place required? duplicates allowed in output?
- **Decide the variant fast:** sorted pair → opposite ends; in-place filter → write index; linked list → fast/slow.
- **State the invariant out loud:** "left points to the next write slot," or "I always move the shorter wall because moving the taller can't help."
- **Code (5–10 min)**, then **test** empty/single/all-same.

**Say out loud:** "Because the array is sorted, I can use two pointers for O(1) space instead of a hashmap."

---

## 📝 Template to Memorize

**Opposite ends (converging):**
```javascript
let l = 0, r = arr.length - 1;
while (l < r) {
  // evaluate arr[l], arr[r]
  if (needBiggerLeft) l++;
  else r--;
}
```

**Same direction (in-place write index):**
```javascript
let w = 0;
for (let r = 0; r < arr.length; r++) {
  if (keep(arr[r])) arr[w++] = arr[r];
}
return w; // new length
```

**Fast & slow (linked list):**
```javascript
let slow = head, fast = head;
while (fast && fast.next) { slow = slow.next; fast = fast.next.next; }
// slow is now the middle (or use meeting for cycle)
```

---

## 🔄 Similar Topics — How to Distinguish

| Feel | Two Pointers? | Use instead | Why |
|------|---------------|-------------|-----|
| pair sum in **sorted** array, O(1) space | ✅ opposite ends | hashmap (if unsorted) | sort enables convergence |
| pair sum, **unsorted**, fine with O(n) space | ❌ | **hashmap** | avoids O(n log n) sort |
| **contiguous subarray** with sum/length condition | ⚠️ becomes | **sliding window** | window = specialized same-direction 2-ptr |
| subarray sum = k with **negatives** | ❌ | **prefix sum + map** | window/2-ptr monotonicity breaks |
| find by value in sorted array | ❌ | **binary search** | O(log n) beats O(n) |

> Rule: **sorted pair/triple → two pointers; contiguous-subarray condition → sliding window; in-place rearrange → write-index two pointers; linked-list traversal tricks → fast/slow.**

➡️ Next module: [06 · Sliding Window](../06-sliding-window/01-concepts-and-patterns.md)
