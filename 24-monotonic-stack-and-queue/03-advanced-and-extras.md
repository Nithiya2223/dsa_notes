# Monotonic Stack & Queue — Advanced Topics & Extras

## 🚀 Advanced Patterns

### 1. Contribution / span counting
Sum of Subarray Minimums (LC 907), Sum of Subarray Ranges — use a monotonic stack to compute, for
each element, how many subarrays it is the min/max of (the span to the previous/next smaller). Turns
O(n²) into O(n).

### 2. Monotonic deque for window aggregates
Sliding Window Maximum/Minimum, and "Shortest Subarray with Sum ≥ K (with negatives)" (LC 862) which
combines prefix sums with a monotonic deque to get O(n).

### 3. Greedy stack for constructing optimal sequences
Remove K Digits, Remove Duplicate Letters (keep lexicographically smallest with each letter once),
Create Maximum Number — pop a worse earlier choice when a better one arrives and the budget/future
occurrences allow.

### 4. Two-bound area problems
Largest Rectangle, Maximal Rectangle, Trapping Rain Water — each element's answer depends on the
**nearest smaller/greater on both sides**; precompute both with monotonic stacks.

### 5. 132 Pattern / stack with a "third" value
LC 456 (132 pattern) uses a decreasing stack while tracking the largest "k" popped — a clever variant
where popped values feed a secondary condition.

### 6. Stock span
Online Stock Span (LC 901): a monotonic stack of (price, span) pairs answers streaming "consecutive
days ≤ today's price."

---

## 🧠 Edge Cases to Always Check

- **Empty / single element** → answers are -1 / 0 / the element itself.
- **All increasing or all decreasing** input — one direction never pops until the sentinel.
- **Equal elements** — `>` vs `>=` decides whether ties pop (affects widths/duplicates).
- **Sentinel flush** (append 0 / index n) so the stack empties (histogram/rain water).
- **Out-of-window removal** from the deque front (sliding window).
- **Leading zeros** after building a number (Remove K Digits).
- **Indices vs values** stored — distances need indices.

---

## 🔗 Hybrid Problems

1. **Trapping Rain Water** = Monotonic Stack *or* Two Pointers (folder 05).
2. **Sliding Window Maximum** = Monotonic Deque + Sliding Window (folders 06, 10).
3. **Shortest Subarray with Sum ≥ K** = Prefix Sum + Monotonic Deque (folder 07).
4. **Remove K Digits / Duplicate Letters** = Monotonic Stack + Greedy (folder 20).
5. **Maximal Rectangle** = Histogram (per-row) + Monotonic Stack + DP.
6. **Sum of Subarray Minimums** = Monotonic Stack contribution counting.

---

## 🎯 Google / Meta / Amazon Specific Patterns

- **Google:** Largest Rectangle, Sum of Subarray Minimums, Shortest Subarray with Sum ≥ K — O(n) monotonic structures with careful invariants.
- **Meta:** Daily Temperatures, Trapping Rain Water, Next Greater Element — fast and clean.
- **Amazon:** Daily Temperatures, Remove K Digits, Online Stock Span, Sliding Window Maximum — practical with edge cases.

---

## ⏱️ Time Management in Interviews

- **Clarify (1 min):** direction (next vs previous, greater vs smaller), ties, window size, indices vs values.
- **Recognize the O(n²) scan urge** as the trigger to reach for a monotonic stack.
- **State the invariant out loud:** "I keep a decreasing stack; when a bigger value arrives, it's the next-greater for everything I pop, and each index is pushed/popped once → O(n)."
- **Remember the sentinel** for area problems.
- **Test:** all-increasing, all-decreasing, single element, ties.

---

## 📝 Template to Memorize

**Next greater (decreasing stack):**
```javascript
const stack = [], ans = new Array(n).fill(-1);
for (let i = 0; i < n; i++) {
  while (stack.length && arr[i] > arr[stack.at(-1)]) ans[stack.pop()] = arr[i]; // or i for distance
  stack.push(i);
}
```

**Monotonic deque (window max):**
```javascript
const dq = [];
for (let i = 0; i < n; i++) {
  while (dq.length && dq[0] <= i - k) dq.shift();            // out of window
  while (dq.length && nums[dq.at(-1)] < nums[i]) dq.pop();   // smaller candidates
  dq.push(i);
  if (i >= k - 1) result.push(nums[dq[0]]);
}
```

---

## 🔄 Similar Topics — How to Distinguish

| Need | Use | Not | Why |
|------|-----|-----|-----|
| next/previous greater/smaller per element | **monotonic stack** | nested loop | O(n) vs O(n²) |
| max/min within a sliding window | **monotonic deque** | heap | deque is O(n), heap O(n log k) |
| matching / nesting / undo | **plain stack** | monotonic | no order invariant needed |
| repeated extremum of a changing set | **heap** | monotonic stack | not position-based |
| build smallest/largest sequence under budget | **greedy monotonic stack** | DP | local pops suffice |

> Rule: **"nearest greater/smaller" → monotonic stack; "window extremum" → monotonic deque; "any-time extremum" → heap; matching/nesting → plain stack.**

➡️ Next module: [25 · Cheatsheets](../25-cheatsheets/pattern-recognition-guide.md)
