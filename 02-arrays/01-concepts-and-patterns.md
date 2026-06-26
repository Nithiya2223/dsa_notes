# Arrays — Concepts & Patterns

> 📐 Before reading this file, read [`00-array-mathematics.md`](./00-array-mathematics.md) for the mathematical foundations that explain WHY these patterns work.

## 🧭 What is an Array?

An **array** is an ordered collection of elements stored in a single, indexable sequence. You
access any element by its **index** (position), starting at 0. Arrays are the most fundamental data
structure — most other structures are built on top of them, and the majority of interview problems
are "array problems" in disguise.

In JavaScript, arrays are flexible objects that can grow/shrink and hold mixed types, but for DSA
we treat them like classic arrays of comparable elements.

```javascript
const arr = [10, 20, 30, 40];
arr[0];        // 10  — direct access by index
arr.length;    // 4
arr.push(50);  // [10,20,30,40,50] — append to end
```

---

## 🖥️ How it works in memory

A classic array is a **contiguous block** of memory — all elements sit back-to-back. Because every
element is the same size and they're adjacent, the address of any element is pure arithmetic.

```
 index:     0      1      2      3
         +------+------+------+------+
 value:  |  10  |  20  |  30  |  40  |
         +------+------+------+------+
 addr:    1000   1008   1016   1024     (8 bytes per slot)

 address(arr[i]) = base + i * elementSize
 address(arr[2]) = 1000 + 2*8 = 1016   -> jump directly. O(1).
```

This is **why**:
- **Access by index is O(1)** — one multiply + add, no scanning.
- **Search by value is O(n)** — you don't know where it is, so you may check every slot.
- **Insert/delete in the middle is O(n)** — to keep things contiguous, everything after the spot must shift.

```
Insert 99 at index 1:
 before: [10][20][30][40][  ]
 shift 20,30,40 right -> [10][  ][20][30][40]
 place:  [10][99][20][30][40]    -> O(n) shifting
```

> JS arrays are technically dynamic objects, but engines optimize dense numeric arrays into real
> contiguous storage, so this complexity model holds in practice.

---

## ⚙️ Core Operations & Complexity

| Operation | Time | Space | Why |
|-----------|------|-------|-----|
| Access `arr[i]` | O(1) | O(1) | Contiguous memory → address = base + i·size |
| Update `arr[i]=x` | O(1) | O(1) | Direct address write |
| Search (unsorted) | O(n) | O(1) | Must potentially scan every element |
| Search (sorted) | O(log n) | O(1) | Binary search halves the range each step |
| Push (append end) | O(1) amortized | O(1) | Occasional resize/copy averaged out |
| Pop (remove end) | O(1) | O(1) | No shifting needed |
| Insert/delete middle | O(n) | O(1) | Elements after the spot must shift |
| `unshift`/`shift` (front) | O(n) | O(1) | Every element reindexes |
| Iterate | O(n) | O(1) | Visit each element once |

> ⚠️ JS gotcha: `shift()` and `unshift()` are **O(n)**, not O(1). For a queue, use an index pointer
> or a real deque rather than repeatedly `shift()`-ing.

---

## 🍎 Analogy

An array is a **row of numbered lockers** bolted to a wall. You can open locker #37 instantly
because you know exactly where it is (O(1) access). But to insert a new locker between #5 and #6,
every locker from #6 onward must be unbolted and shifted down one spot (O(n) insert). And to find
*which* locker holds a red backpack, you might have to open every one (O(n) search).

---

## 🔍 Pattern Recognition — When to Use This

Arrays themselves aren't "a pattern" — but a cluster of **array-scanning patterns** appear over and
over. Recognizing which one applies is the skill.

### Trigger words & phrases in problem statements
- "contiguous **subarray**" → sliding window or prefix sum or Kadane's
- "two numbers that **add up to** target" → hashmap or two pointers
- "**maximum/minimum** subarray sum/product" → Kadane's (dynamic programming on arrays)
- "in-place" / "O(1) extra space" → two pointers / overwrite-in-place
- "**sorted** array" → binary search or two pointers
- "**rotated** sorted array" → modified binary search
- "product of all elements **except** self" → prefix/suffix products
- "find duplicate / missing number" → hashing, marking, or cyclic sort
- "rearrange / partition" → two pointers / Dutch national flag

### Problem shape signals
- **Input type:** a single array (sometimes 2D). 
- **Asked to:** find, count, maximize/minimize, rearrange, or validate.
- **Constraints hint:** sorted → binary search/two pointers; n ≤ 10⁵ → O(n) or O(n log n); "in place" → two pointers.

### Decision flowchart
```mermaid
flowchart TD
    A[Array problem] --> B{Is it sorted?}
    B -->|Yes| C{Looking for a pair/triple or boundary?}
    C -->|Pair/triple| D[Two Pointers]
    C -->|Boundary/target| E[Binary Search]
    B -->|No| F{Asking about a contiguous subarray?}
    F -->|Yes, sum/length| G[Sliding Window or Prefix Sum]
    F -->|Yes, max sum/product| H[Kadane's / DP]
    F -->|No| I{Need 'have I seen X' or counts?}
    I -->|Yes| J[HashMap / HashSet]
    I -->|No| K{Rearrange in place?}
    K -->|Yes| L[Two Pointers / Dutch Flag]
    K -->|No| M[Consider sorting first, then re-route]
```

---

## 🧩 Core Patterns in This Topic

### 1. Linear Scan / Running Aggregate
- **What:** one pass tracking a running value (max, sum, count, min-so-far).
- **When:** "max so far," "best profit," "running sum."
- **Template:**
  ```javascript
  let best = -Infinity;
  for (const x of arr) best = Math.max(best, x);
  ```
- **Solves:** Maximum element, Best Time to Buy/Sell Stock.

### 2. Kadane's Algorithm (max subarray)
- **What:** running sum that resets when it goes negative; track the best seen.
- **When:** "maximum sum contiguous subarray."
- **Template:**
  ```javascript
  let cur = arr[0], best = arr[0];
  for (let i = 1; i < arr.length; i++) {
    cur = Math.max(arr[i], cur + arr[i]); // extend or restart
    best = Math.max(best, cur);
  }
  ```
- **Solves:** Maximum Subarray, Maximum Product Subarray (variant).

### 3. Prefix / Suffix Accumulation
- **What:** precompute cumulative values from the left and/or right.
- **When:** "product/sum except self," repeated range queries.
- **Template:**
  ```javascript
  const prefix = [1];
  for (let i = 0; i < arr.length; i++) prefix[i+1] = prefix[i] * arr[i];
  ```
- **Solves:** Product of Array Except Self.

### 4. Two Pointers (covered in depth in folder 05)
- **What:** two indices moving toward each other or in the same direction.
- **When:** sorted array pair/triple, in-place partition.
- **Template:**
  ```javascript
  let l = 0, r = arr.length - 1;
  while (l < r) { /* move l or r based on a condition */ }
  ```
- **Solves:** Two Sum II, Container With Most Water, 3Sum.

### 5. In-Place Overwrite (slow/fast write pointer)
- **What:** a write pointer lags behind a read pointer to compact/filter in place.
- **When:** "remove element," "move zeroes," "remove duplicates from sorted."
- **Template:**
  ```javascript
  let w = 0;                         // write index
  for (let r = 0; r < arr.length; r++) {
    if (keep(arr[r])) arr[w++] = arr[r];
  }
  ```
- **Solves:** Move Zeroes, Remove Element, Remove Duplicates.

### 6. Cyclic Sort / Index-as-Hash
- **What:** when values are in range `[1..n]` or `[0..n-1]`, use indices as buckets.
- **When:** "find missing/duplicate number in range," O(1) space.
- **Solves:** First Missing Positive, Find the Duplicate (variant).

---

## 🔧 JavaScript Implementation (essential array operations from scratch)

```javascript
// A minimal dynamic array to understand what JS arrays do under the hood.
class DynamicArray {
  constructor() {
    this.data = new Array(2); // backing storage (fixed capacity)
    this.length = 0;          // number of used slots
    this.capacity = 2;
  }

  get(i) {                    // O(1) — direct index
    if (i < 0 || i >= this.length) throw new RangeError("out of bounds");
    return this.data[i];
  }

  set(i, value) {             // O(1)
    if (i < 0 || i >= this.length) throw new RangeError("out of bounds");
    this.data[i] = value;
  }

  push(value) {               // O(1) amortized
    if (this.length === this.capacity) this._resize(this.capacity * 2); // double when full
    this.data[this.length++] = value;
  }

  pop() {                     // O(1)
    if (this.length === 0) return undefined;
    const value = this.data[--this.length];
    this.data[this.length] = undefined; // let GC reclaim
    return value;
  }

  insert(i, value) {          // O(n) — shift right
    if (this.length === this.capacity) this._resize(this.capacity * 2);
    for (let j = this.length; j > i; j--) this.data[j] = this.data[j - 1];
    this.data[i] = value;
    this.length++;
  }

  remove(i) {                 // O(n) — shift left
    const removed = this.data[i];
    for (let j = i; j < this.length - 1; j++) this.data[j] = this.data[j + 1];
    this.length--;
    return removed;
  }

  _resize(newCap) {           // O(n) — copy into bigger block (the amortized cost)
    const bigger = new Array(newCap);
    for (let j = 0; j < this.length; j++) bigger[j] = this.data[j];
    this.data = bigger;
    this.capacity = newCap;
  }
}
```

---

## ⚠️ Common Mistakes & Pitfalls

1. **Using `shift()`/`unshift()` in a loop.** They're O(n) each → O(n²) overall.
   ```javascript
   // BAD: O(n^2)
   while (arr.length) process(arr.shift());
   // GOOD: O(n) — iterate with an index
   for (let i = 0; i < arr.length; i++) process(arr[i]);
   ```

2. **Off-by-one with `length`.** Valid indices are `0 .. length-1`. `arr[arr.length]` is `undefined`.

3. **Sorting numbers without a comparator.** `[10,2,1].sort()` → `[1,10,2]` (lexicographic!). Always `arr.sort((a,b)=>a-b)`.

4. **Mutating while iterating.** Removing items inside a `for` loop shifts indices and skips elements. Iterate backward or build a new array.
   ```javascript
   // BAD: skips elements
   for (let i = 0; i < arr.length; i++) if (bad(arr[i])) arr.splice(i, 1);
   // GOOD: iterate backward
   for (let i = arr.length - 1; i >= 0; i--) if (bad(arr[i])) arr.splice(i, 1);
   ```

5. **Shared references when "copying."** `const b = a;` shares the same array. Use `[...a]` or `a.slice()` for a shallow copy.

6. **Creating a 2D array with shared rows.** `Array(n).fill(Array(m).fill(0))` makes every row the *same* array. Use `Array.from({length:n}, () => Array(m).fill(0))`.

---

## 🔗 How This Connects to Other Topics

- **HashMaps** — "have I seen this value?" turns O(n²) array scans into O(n).
- **Two Pointers / Sliding Window** — specialized array-scanning patterns (folders 05, 06).
- **Prefix Sum** — precomputation pattern for range queries (folder 07).
- **Binary Search** — on sorted or rotated arrays (folder 12).
- **Sorting** — many array problems become trivial once sorted (folder 13).
- **Dynamic Programming** — Kadane's is DP; many DP problems live on arrays (folder 19).

---

## 📚 Prerequisites

- [How Memory Works](../01-foundations/01-how-memory-works.md) — why arrays are O(1) access / O(n) insert.
- [Time Complexity](../01-foundations/02-time-complexity.md) — to follow the complexity reasoning.
- [How To Think About Problems](../01-foundations/07-how-to-think-about-problems.md) — the framework you'll apply to every problem next.

➡️ Practice: [02 · Interview Questions](./02-interview-questions.md)
