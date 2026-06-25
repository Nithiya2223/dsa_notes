# Arrays — Advanced Topics & Extras

## 🚀 Advanced Patterns

### 1. Cyclic Sort (values in range [1..n] or [0..n-1])
When values map to indices, place each value at its "home" index in O(n) time, O(1) space. Powers
*Find Missing/Duplicate* and *First Missing Positive*.
```javascript
function cyclicSort(nums) {
  let i = 0;
  while (i < nums.length) {
    const correct = nums[i] - 1;                 // value v belongs at index v-1
    if (nums[i] >= 1 && nums[i] <= nums.length && nums[i] !== nums[correct]) {
      [nums[i], nums[correct]] = [nums[correct], nums[i]]; // swap home
    } else i++;
  }
  return nums; // now nums[i] should be i+1; any mismatch reveals missing/duplicate
}
```

### 2. Index-as-Hash (sign marking)
Encode "seen" by negating the value at the index a number points to — O(1) space dedup/missing.
```javascript
function findDuplicates(nums) { // values in [1..n]
  const res = [];
  for (const x of nums) {
    const idx = Math.abs(x) - 1;
    if (nums[idx] < 0) res.push(Math.abs(x)); // already marked → duplicate
    else nums[idx] = -nums[idx];              // mark as seen
  }
  return res;
}
```

### 3. Dutch National Flag (3-way partition)
Partition into <pivot, ==pivot, >pivot in one pass (see Sort Colors).

### 4. Prefix + HashMap (subarray counting)
Combine prefix sums with a map of seen prefixes to count subarrays with a target sum in O(n) (see folder 07).

### 5. Boyer–Moore Voting (majority element)
Find an element appearing > n/2 times in O(n) time, O(1) space.
```javascript
function majority(nums) {
  let count = 0, cand = null;
  for (const x of nums) {
    if (count === 0) cand = x;
    count += (x === cand) ? 1 : -1;
  }
  return cand;
}
```

---

## 🧠 Edge Cases to Always Check

- **Empty array** `[]` — return early or your loops/`arr[0]` may break.
- **Single element** — many two-pointer/window loops assume length ≥ 2.
- **All identical elements** — duplicate handling, 3Sum dedup.
- **All negative / all positive** — Kadane's must return the max single element, not 0.
- **Already sorted / reverse sorted** — worst case for some algorithms (quicksort pivots).
- **Large products** — `Number.MAX_SAFE_INTEGER` is 2⁵³−1; use BigInt if products exceed it.
- **Duplicates** — decide whether they're allowed in the output (3Sum) before coding.
- **k larger than length** in rotations — always `k %= n`.

---

## 🔗 Hybrid Problems

1. **Subarray Sum Equals K** = Arrays + Prefix Sum + HashMap. Prefix sums turn "subarray sum" into "have I seen prefix − k?" (folder 07).
2. **Sliding Window Maximum** = Arrays + Monotonic Deque. Maintain a decreasing deque of indices (folders 06/24).
3. **Merge Intervals** = Arrays + Sorting + Greedy sweep (folder 23).
4. **Search in Rotated Sorted Array** = Arrays + Binary Search with extra invariant (folder 12).

---

## 🎯 Google / Meta / Amazon Specific Patterns

- **Google:** prefers reasoning-heavy array problems — Trapping Rain Water, Next Permutation, "explain your invariant." Expect follow-ups pushing for O(1) space.
- **Meta:** loves the staples — Two Sum, 3Sum, Move Zeroes, Product Except Self — but at speed, plus follow-ups (k-Sum, streaming). Clean code and dedup correctness matter.
- **Amazon:** Best Time to Buy/Sell variations, Kadane's, two-pointer container/rain-water problems. Tends to value clear complexity discussion and edge-case handling.

---

## ⏱️ Time Management in Interviews

- **Clarification (1–2 min):** sorted? duplicates? negatives? in-place required? value range?
- **Brute force (1 min):** state it and its complexity to anchor the discussion.
- **Move to optimal:** once you've stated brute force, immediately reach for the leverage point (hashmap? sort? two pointers? prefix?). Don't code brute force unless asked.
- **Coding (10–15 min):** narrate the invariant ("left pointer always points to the next write slot").
- **Testing (3–5 min):** run the normal case, then empty/single/all-same.

**Say out loud:** "The brute force is O(n²) because of the nested scan. Since n can be 10⁵, I want
O(n). I notice I keep searching for a complement / a previous max, which suggests a hashmap /
running variable…"

---

## 📝 Template to Memorize

The **write-index (slow/fast) in-place filter** — it powers Move Zeroes, Remove Element, Remove
Duplicates, and partitioning:

```javascript
let w = 0;                              // next write position
for (let r = 0; r < arr.length; r++) {  // read pointer scans everything
  if (shouldKeep(arr[r])) {
    arr[w] = arr[r];                    // compact kept elements to the front
    w++;
  }
}
// arr[0..w-1] is the result; w is the new logical length
```

And the **two-pointers-from-both-ends** skeleton:

```javascript
let l = 0, r = arr.length - 1;
while (l < r) {
  // evaluate arr[l] & arr[r]; move the pointer that can't improve the answer
  if (condition) l++; else r--;
}
```

---

## 🔄 Similar Topics — How to Distinguish

| If the problem is about… | and you're tempted by… | use this instead because… |
|--------------------------|------------------------|----------------------------|
| contiguous subarray with a **sum/length** condition | nested loops | **Sliding Window** (variable size) — each element enters/leaves once |
| contiguous subarray sum equal to **exact k** (with negatives) | sliding window | **Prefix Sum + HashMap** — window fails with negatives |
| **pair/triple** in a **sorted** array | hashmap | **Two Pointers** — O(1) space, leverages sort |
| **max/min** contiguous sum/product | brute pairs | **Kadane's** — O(n) running state |
| find by value in a **sorted** array | linear scan | **Binary Search** — O(log n) |

> Rule of thumb: **"subarray + positive numbers only" → sliding window; "subarray + any numbers / exact sum" → prefix sum + map; "pair in sorted" → two pointers.**

➡️ Next module: [03 · Strings](../03-strings/01-concepts-and-patterns.md)
