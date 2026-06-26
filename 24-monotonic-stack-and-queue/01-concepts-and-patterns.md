# Monotonic Stack & Queue — Concepts & Patterns

## 🧭 What is a Monotonic Stack / Queue?

A **monotonic stack** is a stack whose elements stay **sorted** (always increasing or always
decreasing) as you push. To keep that invariant, you **pop** elements that would break it *before*
pushing — and those pops are exactly the "answers" to **next/previous greater/smaller** questions. A
**monotonic deque** does the same for a sliding window (popping from both ends), giving window
max/min in O(n).

This is the specialized tool that turns "for each element, find the next bigger one" from O(n²) into
**O(n)**.

```javascript
// "Next greater element" → decreasing stack of indices.
// When a bigger value arrives, it's the answer for everything we pop.
```

---

## 🖥️ How it works in memory

A plain array used as a stack/deque holds **indices** (or values), maintained in monotonic order. The
amortized magic: each element is **pushed once and popped at most once**, so even with the inner
`while` loop, total work is **O(n)**.

```
Next Greater Element for [2, 1, 2, 4, 3]   (decreasing stack of indices)

 i=0 v=2  stack empty → push 0           stack(vals): [2]
 i=1 v=1  1<2 → push 1                    [2,1]
 i=2 v=2  2>1 → pop 1 (ans[1]=2); 2==2 push → [2,2] (push 2)
 i=3 v=4  4>2 pop, 4>2 pop → ans[0]=4,ans[2]=4; push 3   [4]
 i=4 v=3  3<4 → push 4                    [4,3]
 leftover (0 → none): ans = [4,2,4,-1,-1]

Each index enters and leaves the stack once → O(n) total despite the nested while.
```

**Why amortized O(n):** the inner `while` can pop many items in one step, but across the whole run
each item is popped exactly once. Sum of all pops ≤ n → O(n).

---

## ⚙️ Core Operations & Complexity

| Pattern | Time | Space | Why |
|---------|------|-------|-----|
| Next/Previous Greater/Smaller | O(n) | O(n) | each index pushed/popped once |
| Largest Rectangle in Histogram | O(n) | O(n) | monotonic increasing stack |
| Trapping Rain Water (stack) | O(n) | O(n) | pop to compute trapped water |
| Sliding Window Maximum/Minimum | O(n) | O(k) | monotonic deque |
| Stock Span / Daily Temperatures | O(n) | O(n) | monotonic stack |

---

## 🍎 Analogy

A monotonic stack is like a **line of people who can only see over shorter people in front of them**.
As a taller person arrives at the back, everyone shorter directly in front "gets their answer" (the
taller person is their next-greater) and steps out of line. The line therefore always stays ordered
by height. A monotonic deque is the same line but bounded to a **fixed-width window** — people who
fall out of the window also leave from the front.

---

## 🔍 Pattern Recognition — When to Use This

### Trigger words & phrases
- "**next greater / next smaller / previous greater / previous smaller** element" → monotonic stack.
- "**warmer temperature**, **stock span**, **how many days until**" → monotonic stack.
- "**largest rectangle** in a histogram / maximal rectangle" → monotonic stack.
- "**trapping rain water**" (stack approach) → monotonic stack.
- "**sliding window maximum / minimum**" → monotonic **deque**.
- "**remove k digits** to make the smallest / build largest number" → monotonic stack (greedy).

### Problem shape signals
- For each element you need a relationship to the **nearest larger/smaller** element.
- You're tempted to write a nested loop "for each i, scan forward/back" — that O(n²) scan is the cue.
- A window where you need the extreme value efficiently.

### Decision flowchart
```mermaid
flowchart TD
    A[For each element, need nearest greater/smaller?] -->|Yes| B{Direction?}
    B -->|Next greater| C[Decreasing stack, scan left→right]
    B -->|Next smaller| D[Increasing stack, scan left→right]
    B -->|Previous greater/smaller| E[Same, but answer comes from stack top before pushing]
    A -->|Span/area bounded by smaller| F[Increasing stack: histogram / rain water]
    A -->|Max/min in a sliding window| G[Monotonic deque]
    A -->|Build best number under a budget| H[Monotonic stack greedy: remove-k-digits]
```

> Memory aid: **next *greater* → keep a *decreasing* stack** (pop smaller ones; the arrival is their
> answer). **Next *smaller* → keep an *increasing* stack.**

---

## 🧩 Core Patterns in This Topic

### 1. Next Greater Element (decreasing stack)
- **When:** "next warmer/taller/greater."
```javascript
const stack = []; // indices, values decreasing
const ans = new Array(n).fill(-1);
for (let i = 0; i < n; i++) {
  while (stack.length && arr[i] > arr[stack.at(-1)]) ans[stack.pop()] = arr[i];
  stack.push(i);
}
```

### 2. Previous Smaller/Greater (peek before push)
- **When:** boundaries for histogram, "previous warmer day." The stack top *before* pushing is the answer.

### 3. Histogram / Rain Water (increasing stack)
- **When:** largest rectangle, water trapped. Pop when a shorter bar appears; compute area/water with the popped bar as the limiting height.

### 4. Monotonic Deque (window extrema)
- **When:** sliding window maximum/minimum. Front holds the current extreme; pop stale (out-of-window) from front, smaller candidates from back.

### 5. Greedy Monotonic Stack (build best sequence)
- **When:** "remove k digits to minimize," "remove duplicate letters," "create maximum number." Pop a worse earlier choice when a better one arrives and budget allows.

---

## 🔧 JavaScript Implementation

```javascript
// --- Next Greater Element (to the right); -1 if none ---
function nextGreater(arr) {
  const n = arr.length, ans = new Array(n).fill(-1), stack = []; // indices, decreasing values
  for (let i = 0; i < n; i++) {
    while (stack.length && arr[i] > arr[stack.at(-1)]) ans[stack.pop()] = arr[i];
    stack.push(i);
  }
  return ans;
}

// --- Monotonic deque: sliding window maximum ---
function maxSlidingWindow(nums, k) {
  const dq = [], res = []; // dq holds indices; nums values decreasing
  for (let i = 0; i < nums.length; i++) {
    while (dq.length && dq[0] <= i - k) dq.shift();             // drop out-of-window from front
    while (dq.length && nums[dq.at(-1)] < nums[i]) dq.pop();    // drop smaller from back
    dq.push(i);
    if (i >= k - 1) res.push(nums[dq[0]]);                      // front is the window max
  }
  return res;
}

// --- Largest rectangle in histogram (increasing stack) ---
function largestRectangle(heights) {
  const stack = []; let best = 0;
  for (let i = 0; i <= heights.length; i++) {
    const h = i === heights.length ? 0 : heights[i]; // sentinel to flush
    while (stack.length && heights[stack.at(-1)] >= h) {
      const height = heights[stack.pop()];
      const width = stack.length ? i - stack.at(-1) - 1 : i;
      best = Math.max(best, height * width);
    }
    stack.push(i);
  }
  return best;
}
```

---

## ⚠️ Common Mistakes & Pitfalls

1. **Wrong monotonic direction.** Next *greater* needs a *decreasing* stack; next *smaller* needs an
   *increasing* stack. Swapping them inverts the answers.

2. **Storing values when you need indices** (or vice versa). For distances/widths you need **indices**;
   for the next value itself, either works — be deliberate.

3. **`>` vs `>=` when popping.** Affects handling of equal elements (e.g., histogram width with
   duplicate heights). Decide based on whether ties should be popped.

4. **Forgetting the sentinel flush.** In histogram/rain-water, process a final `0`-height (or index n)
   so the stack fully empties at the end.

5. **Sliding window deque: not removing out-of-window indices** from the front → stale maxima.

6. **Using `shift()` on a large array as a deque front-pop** — O(n). For huge inputs, use a real deque
   or index pointer (folder 10).

---

## 🔗 How This Connects to Other Topics

- **Stacks** — monotonic stack is a specialized stack (folder 09).
- **Queues / Deque** — monotonic deque for windows (folder 10).
- **Sliding Window** — window max/min (folder 06).
- **Two Pointers** — rain water also has a two-pointer solution (folder 05).
- **Greedy** — remove-k-digits and friends are greedy monotonic stacks (folder 20).

---

## 📚 Prerequisites

- [Stacks](../09-stacks/01-concepts-and-patterns.md) and [Queues](../10-queues/01-concepts-and-patterns.md).
- [Sliding Window](../06-sliding-window/01-concepts-and-patterns.md).

➡️ Practice: [02 · Interview Questions](./02-interview-questions.md)
