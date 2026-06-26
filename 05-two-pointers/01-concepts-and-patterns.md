# Two Pointers — Concepts & Patterns

## 🧭 What is the Two Pointers Technique?

**Two pointers** is a technique where you use **two index variables** that move through a data
structure according to some rule, instead of using nested loops. By coordinating their movement,
you often collapse an **O(n²) brute force into O(n)**.

It's not a data structure — it's a *movement strategy* over arrays, strings, or linked lists.

```javascript
let left = 0, right = arr.length - 1;
while (left < right) {
  // decide based on arr[left] and arr[right], then move one (or both)
}
```

---

## 🖥️ How it works in memory

Two pointers are just two integer indices (a few bytes on the stack) into the **same contiguous
array**. There's no extra data structure — that's why the space is **O(1)**.

```
arr = [1, 3, 5, 7, 9, 11]
       ^                 ^
      left              right     (opposite ends, closing in)

Each step you read arr[left] and arr[right] (O(1) each), then advance a pointer.
Total moves across the whole run ≤ n  ->  O(n) time, O(1) space.
```

The key efficiency insight: each pointer **only moves in one direction and never backtracks**, so
the *total* number of moves is bounded by `n`, not `n²`.

---

## ⚙️ Core Operations & Complexity

| Variant | Time | Space | Why |
|---------|------|-------|-----|
| Opposite ends (converge) | O(n) | O(1) | Each pointer crosses the array once |
| Same direction (fast/slow) | O(n) | O(1) | Each pointer advances ≤ n times |
| Two arrays (merge) | O(n+m) | O(1) | Walk both once |
| Sort + two pointers | O(n log n) | O(1)* | Sorting dominates; *excluding output |
| Cycle detection (Floyd) | O(n) | O(1) | Fast laps slow within n steps |

> Two pointers usually beats hashing on **space** (O(1) vs O(n)) but often requires **sorted** input.

---

## 🍎 Analogy

Think of **two people reading a guest list from opposite ends to find two names that together owe
exactly $100**. The person at the cheap end and the person at the expensive end compare their two
values: if the total is too high, the high-end reader steps inward to a cheaper name; if too low,
the low-end reader steps inward to a pricier name. They meet in the middle having checked the right
pairs without trying every combination.

---

## 🔍 Pattern Recognition — When to Use This

### Trigger words & phrases
- "**sorted** array" + "find a pair/triplet" → opposite-ends two pointers.
- "two numbers that sum to target" (sorted) → opposite ends.
- "remove / move / partition **in place**" → same-direction (write index).
- "**palindrome**" → opposite ends.
- "container / max area / trap water (from both sides)" → opposite ends with greedy move.
- "linked list: middle / nth from end / cycle" → fast & slow.
- "merge two sorted ___" → two pointers across two sequences.

### Problem shape signals
- Input is **sorted** (or you can sort it) and you need a **pair/triple** → opposite ends.
- You need **O(1) extra space** and an in-place rearrangement → same-direction write pointer.
- You're scanning a structure for a **relationship between two positions**.

### Decision flowchart
```mermaid
flowchart TD
    A[Two-pointer candidate] --> B{Linked list?}
    B -->|Yes| C[Fast & Slow pointers: cycle / middle / nth-from-end]
    B -->|No| D{Array sorted or sortable?}
    D -->|Yes| E{Looking for pair/triple with a sum/condition?}
    E -->|Yes| F[Opposite ends, converge]
    D -->|No or in-place rearrange| G{Filter/partition/compact in place?}
    G -->|Yes| H[Same direction: slow write, fast read]
    A --> I{Merging two sequences?}
    I -->|Yes| J[Two pointers, one per sequence]
```

---

## 🧩 Core Patterns in This Topic

### 1. Opposite Ends (converging)
- **What:** `left` starts at 0, `right` at end; move inward based on a comparison.
- **When:** sorted-array pair sum, palindrome, container/area, trapping water.
- **Template:**
  ```javascript
  let l = 0, r = arr.length - 1;
  while (l < r) {
    if (condition(arr[l], arr[r])) l++;   // need a bigger left value
    else r--;                              // need a smaller right value
  }
  ```
- **Solves:** Two Sum II, Valid Palindrome, Container With Most Water.

### 2. Same Direction (slow/fast write pointer)
- **What:** a slow "write" pointer trails a fast "read" pointer to compact/filter in place.
- **When:** remove element/duplicates, move zeroes, partition.
- **Template:**
  ```javascript
  let w = 0;                                // slow / write
  for (let r = 0; r < arr.length; r++) {    // fast / read
    if (keep(arr[r])) arr[w++] = arr[r];
  }
  return w; // new length
  ```
- **Solves:** Remove Duplicates, Remove Element, Move Zeroes.

### 3. Fast & Slow (Floyd's tortoise/hare)
- **What:** one pointer moves 2×, the other 1×.
- **When:** linked-list cycle, find middle, nth-from-end (with a head start), duplicate number.
- **Template:**
  ```javascript
  let slow = head, fast = head;
  while (fast && fast.next) { slow = slow.next; fast = fast.next.next;
    if (slow === fast) { /* cycle */ } }
  ```
- **Solves:** Linked List Cycle, Middle of List, Find the Duplicate Number.

### 4. Three Pointers (fix one + two pointers)
- **What:** fix an outer index, run opposite-ends two pointers on the rest.
- **When:** 3Sum, 3Sum Closest, 4Sum, Dutch National Flag (low/mid/high).
- **Solves:** 3Sum, Sort Colors.

### 5. Two-Sequence Merge
- **What:** a pointer per sorted sequence, advance the smaller.
- **When:** merge sorted arrays/lists, intersection of sorted arrays.
- **Solves:** Merge Sorted Array, Merge Two Sorted Lists.

---

## 🔧 JavaScript Implementation (reusable templates)

```javascript
// --- Opposite ends: pair with target sum in a SORTED array ---
function twoSumSorted(arr, target) {
  let l = 0, r = arr.length - 1;
  while (l < r) {
    const sum = arr[l] + arr[r];
    if (sum === target) return [l, r];
    if (sum < target) l++;     // too small → raise the low end
    else r--;                  // too big → lower the high end
  }
  return [];
}

// --- Same direction: remove all occurrences of `val` in place ---
function removeElement(arr, val) {
  let w = 0;
  for (let r = 0; r < arr.length; r++) {
    if (arr[r] !== val) arr[w++] = arr[r]; // keep wanted elements compacted
  }
  return w; // logical length
}

// --- Fast & slow: detect a cycle in a linked list ---
function hasCycle(head) {
  let slow = head, fast = head;
  while (fast && fast.next) {
    slow = slow.next;          // 1 step
    fast = fast.next.next;     // 2 steps
    if (slow === fast) return true; // they meet → cycle
  }
  return false;
}

// --- Dutch National Flag: three pointers ---
function sortColors(nums) {
  let low = 0, mid = 0, high = nums.length - 1;
  while (mid <= high) {
    if (nums[mid] === 0) { [nums[low], nums[mid]] = [nums[mid], nums[low]]; low++; mid++; }
    else if (nums[mid] === 2) { [nums[mid], nums[high]] = [nums[high], nums[mid]]; high--; }
    else mid++;
  }
  return nums;
}
```

---

## ⚠️ Common Mistakes & Pitfalls

1. **Using two pointers on unsorted data for sum problems.** Opposite-ends sum logic *requires*
   order. Sort first (O(n log n)) or use a hashmap instead.

2. **Wrong loop condition (`<` vs `<=`).** For converging pointers seeking a *pair*, use `l < r`
   (a pair needs two distinct indices). Using `<=` may compare an element with itself.

3. **Forgetting to skip duplicates** in 3Sum-style problems → duplicate triplets in the output.

4. **Moving both pointers when only one should move.** In Container With Most Water you move only
   the *shorter* wall; moving both can skip the optimal pair.

5. **Off-by-one in same-direction compaction.** Return the write index `w` (the new length), and
   remember elements after `w` are stale.

6. **Fast pointer null checks.** Always guard `fast && fast.next` before `fast.next.next`, or you'll
   dereference `null`.

---

## 🔗 How This Connects to Other Topics

- **Sorting** — many two-pointer solutions begin with a sort (folder 13).
- **Sliding Window** — a same-direction two-pointer specialization for subarrays (folder 06).
- **Linked Lists** — fast/slow is the backbone of cycle/middle problems (folder 08).
- **Binary Search** — alternative when you need O(log n) on sorted data (folder 12).
- **Arrays/Strings** — the substrate for most two-pointer problems.

---

## 📚 Prerequisites

- [Arrays — Concepts & Patterns](../02-arrays/01-concepts-and-patterns.md).
- [Sorting basics](../13-sorting/01-concepts-and-patterns.md) (for "sort + two pointers").
- [How To Think About Problems](../01-foundations/07-how-to-think-about-problems.md).

➡️ Practice: [02 · Interview Questions](./02-interview-questions.md)
