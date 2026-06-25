# Sliding Window — Concepts & Patterns

## 🧭 What is the Sliding Window Technique?

**Sliding window** maintains a contiguous range (a "window") `[left, right]` over an array or string
and **slides** it forward, updating an aggregate (sum, count, frequency map) **incrementally**
instead of recomputing from scratch. It turns the brute-force "examine every subarray/substring"
(O(n²)/O(n³)) into a single **O(n)** pass.

It is a specialization of the same-direction two-pointers idea, applied to **contiguous subarrays/
substrings**.

```javascript
let left = 0, windowState = 0;
for (let right = 0; right < arr.length; right++) {
  windowState += arr[right];          // expand: add the new element
  while (/* window invalid */) {
    windowState -= arr[left]; left++; // shrink: remove from the left
  }
  // record answer using current window [left, right]
}
```

---

## 🖥️ How it works in memory

The window is just **two indices** plus a small aggregate (a number, or a frequency `Map`). No copy
of the subarray is made — you reference the original array.

```
arr = [2, 1, 5, 1, 3, 2]      target subarray sum ≥ 7
       L        R
window [2,1,5] sum=8  -> valid, try to shrink
        L     R
window [1,5]  sum=6   -> invalid, expand R
        L        R
window [1,5,1] sum=7  -> valid ...

Each index (L and R) only moves FORWARD, never back.
Total moves ≤ 2n  ->  O(n) time, O(1)/O(k) space.
```

**Why O(n):** every element is **added once** (when `right` passes it) and **removed at most once**
(when `left` passes it). The work per element is O(1), so the whole scan is O(n).

---

## ⚙️ Core Operations & Complexity

| Window type | Time | Space | Why |
|-------------|------|-------|-----|
| Fixed-size (size k) | O(n) | O(1)–O(k) | Add new, drop oldest each step |
| Variable-size (grow/shrink) | O(n) | O(charset)/O(k) | Each index moves ≤ n total |
| With frequency map | O(n) | O(k) | Map holds ≤ k distinct items |
| With monotonic deque (window max) | O(n) | O(k) | Each index pushed/popped once |

---

## 🍎 Analogy

A sliding window is like looking at a **train through a fixed-width tunnel opening**. As the train
moves, a new car enters the view on one side and an old car leaves on the other — you never re-count
the whole train, you just adjust for the one car that entered and the one that left. The "view" is
your window; the adjustment is the incremental update.

---

## 🔍 Pattern Recognition — When to Use This

### Trigger words & phrases
- "**contiguous** subarray / **substring**" + (longest/shortest/max/min/count) → sliding window.
- "longest substring **without repeating** / with **at most k distinct**" → variable window + map.
- "subarray of **size k** with max/min sum/average" → fixed window.
- "smallest subarray with sum **≥ target**" → variable window (shrink while valid).
- "permutation / anagram **in** a string" → fixed window + frequency match.
- "maximum in each window of size k" → window + **monotonic deque**.

> ⚠️ Sliding window needs a **monotonic relationship**: growing the window should only increase (or
> only decrease) the aggregate. This holds for **non-negative** sums/counts. With **negative
> numbers** in sum problems, the window can be non-monotonic → use **prefix sum + hashmap** (folder 07).

### Problem shape signals
- Input: array or string. Asked: longest/shortest/count/max/min over **contiguous** ranges.
- A brute force would loop over all subarrays (O(n²)) and you want O(n).

### Decision flowchart
```mermaid
flowchart TD
    A[Contiguous subarray/substring problem] --> B{Window size fixed (given k)?}
    B -->|Yes| C{Need max/min in window?}
    C -->|Yes| D[Fixed window + Monotonic Deque]
    C -->|No, sum/avg| E[Fixed window: add new, drop oldest]
    B -->|No, size varies| F{All values non-negative?}
    F -->|Yes| G[Variable window: grow right, shrink left while invalid/valid]
    F -->|No (sum w/ negatives)| H[Prefix Sum + HashMap instead]
    G --> I{Counting distinct/frequency?}
    I -->|Yes| J[Window + frequency Map + match counter]
```

---

## 🧩 Core Patterns in This Topic

### 1. Fixed-Size Window
- **When:** "subarray of size k" — max sum, average, etc.
- **Template:**
  ```javascript
  let sum = 0, best = -Infinity;
  for (let r = 0; r < arr.length; r++) {
    sum += arr[r];                       // add new
    if (r >= k - 1) {                    // window full
      best = Math.max(best, sum);
      sum -= arr[r - k + 1];             // drop oldest
    }
  }
  ```

### 2. Variable-Size Window — Longest valid
- **When:** "longest substring/subarray satisfying a constraint."
- **Template:** expand `right`; while window **invalid**, shrink `left`; record max length.
  ```javascript
  let left = 0, best = 0;
  for (let right = 0; right < n; right++) {
    add(arr[right]);
    while (invalid()) { remove(arr[left]); left++; }
    best = Math.max(best, right - left + 1);
  }
  ```

### 3. Variable-Size Window — Shortest valid
- **When:** "smallest subarray with sum ≥ target."
- **Template:** expand `right`; while window **valid**, record min length and shrink `left`.
  ```javascript
  let left = 0, sum = 0, best = Infinity;
  for (let right = 0; right < n; right++) {
    sum += arr[right];
    while (sum >= target) { best = Math.min(best, right - left + 1); sum -= arr[left++]; }
  }
  ```

### 4. Window with Frequency Map + Match Counter
- **When:** anagrams/permutations in a string, "at most/exactly k distinct," min window substring.
- **Template:** maintain `need`/`window` counts and a `have === required` validity check.

### 5. Window + Monotonic Deque (max/min in window)
- **When:** "sliding window maximum." Deque holds indices in decreasing value order; front is the max.
- See folder 24 for the monotonic deque deep dive.

---

## 🔧 JavaScript Implementation (the canonical templates)

```javascript
// --- Fixed window: max sum of any subarray of size k ---
function maxSumFixed(arr, k) {
  let sum = 0, best = -Infinity;
  for (let r = 0; r < arr.length; r++) {
    sum += arr[r];
    if (r >= k - 1) {
      best = Math.max(best, sum);
      sum -= arr[r - k + 1]; // slide: remove element leaving the window
    }
  }
  return best;
}

// --- Variable window: longest substring with at most k distinct chars ---
function longestKDistinct(s, k) {
  const count = new Map();
  let left = 0, best = 0;
  for (let right = 0; right < s.length; right++) {
    const c = s[right];
    count.set(c, (count.get(c) || 0) + 1);     // expand
    while (count.size > k) {                    // too many distinct → shrink
      const lc = s[left];
      count.set(lc, count.get(lc) - 1);
      if (count.get(lc) === 0) count.delete(lc);
      left++;
    }
    best = Math.max(best, right - left + 1);
  }
  return best;
}

// --- Variable window: minimum length subarray with sum >= target (positives) ---
function minSubarrayLen(target, nums) {
  let left = 0, sum = 0, best = Infinity;
  for (let right = 0; right < nums.length; right++) {
    sum += nums[right];
    while (sum >= target) {
      best = Math.min(best, right - left + 1);
      sum -= nums[left++];
    }
  }
  return best === Infinity ? 0 : best;
}
```

---

## ⚠️ Common Mistakes & Pitfalls

1. **Applying it to sums with negative numbers.** The window aggregate is no longer monotonic, so
   shrinking logic breaks. Use **prefix sum + hashmap** (folder 07).

2. **Recomputing the window from scratch** each step (an inner loop summing the window) → that's
   O(n·k), defeating the purpose. Update **incrementally**.

3. **Off-by-one in window size.** Window length is `right - left + 1`. Fixed window is "full" when
   `right - left + 1 === k`, i.e. `right >= k - 1`.

4. **Forgetting to delete zero-count keys** from the frequency map → `map.size` overcounts distinct
   elements and the shrink condition misfires.

5. **Shrinking with `if` instead of `while`.** Sometimes you must shrink multiple times to restore
   validity; use a `while` loop.

6. **Mixing "longest" and "shortest" templates.** Longest: shrink while *invalid*, then record.
   Shortest: record while *valid*, then shrink. Don't swap them.

---

## 🔗 How This Connects to Other Topics

- **Two Pointers** — sliding window is the same-direction two-pointer specialized to subarrays (folder 05).
- **HashMaps** — frequency maps track window contents (folder 04).
- **Prefix Sum** — the fallback when negatives break the window (folder 07).
- **Monotonic Deque** — window max/min (folder 24).
- **Strings** — the majority of substring problems (folder 03).

---

## 📚 Prerequisites

- [Two Pointers — Concepts](../05-two-pointers/01-concepts-and-patterns.md).
- [HashMaps & Sets](../04-hashmaps-and-sets/01-concepts-and-patterns.md) — for frequency windows.
- [Arrays](../02-arrays/01-concepts-and-patterns.md).

➡️ Practice: [02 · Interview Questions](./02-interview-questions.md)
