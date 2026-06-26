# Greedy — Concepts & Patterns

## 🧭 What is a Greedy Algorithm?

A **greedy algorithm** builds a solution step by step, always making the choice that looks **best
right now** (the local optimum), never reconsidering. When the problem has the right structure, these
local choices add up to the **global optimum** — and the algorithm is dramatically simpler and faster
than DP.

The catch: greedy only works when a **greedy choice is provably safe**. The whole skill is
recognizing *when* that's true (and proving it), versus when you actually need DP.

```javascript
// Coin change with canonical coins [1,5,10,25]: greedily take the largest coin ≤ remaining.
// This is OPTIMAL for US coins — but NOT for arbitrary coin sets (then you need DP).
```

---

## 🖥️ How it works in memory

Greedy is usually a **single pass** (sometimes after a sort), keeping a little running state — no
table, no recursion. That's why it's typically **O(n)** or **O(n log n)** (the sort) with **O(1)**
extra space.

```
Activity selection (max non-overlapping intervals):
  sort by END time, then sweep:
  [==a==]   [===c===]
      [==b==]      [=d=]
  pick a (ends first) → skip b (overlaps) → pick c → pick d
  Greedy "earliest finish" is provably optimal → O(n log n) sort + O(n) sweep.
```

**Why it can be O(1) space / one pass:** since we never reconsider a choice, we don't store
subproblem results (unlike DP). We commit and move on. The proof that this is safe is the
**exchange argument**: show that any optimal solution can be transformed into the greedy one without
getting worse.

---

## ⚙️ Core Operations & Complexity

| Aspect | Typical | Notes |
|--------|---------|-------|
| Sort (common first step) | O(n log n) | by end time, ratio, frequency, etc. |
| Greedy sweep | O(n) | one pass, running state |
| With a heap (greedy by priority) | O(n log n) | always take the best available |
| Space | O(1)–O(n) | usually O(1) beyond the sort |

> Greedy is *faster* than DP when it applies (O(n log n) vs O(n²)+), but it's *wrong* when local
> choices interact. **Always sanity-check correctness** — a counterexample kills a greedy idea fast.

---

## 🍎 Analogy

Greedy is **packing a suitcase by always grabbing the most valuable item that still fits**, never
repacking. For some problems (fractional items) this is perfectly optimal. For others (indivisible
items where a combo beats the single best) it fails — that's the 0/1 knapsack, which needs DP.
Knowing which suitcase you're packing is the art.

---

## 🔍 Pattern Recognition — When to Use This

### Trigger words & phrases
- "**maximum number of** non-overlapping / activities / intervals" → sort by end, greedy pick.
- "**minimum number of** jumps / platforms / arrows" → greedy reach/coverage.
- "**can you reach / is it possible**" with a furthest-reach idea → greedy.
- "assign / schedule to **minimize/maximize**" with a safe ordering → greedy + sort.
- "always take the **largest/smallest/most frequent**" → greedy + heap.
- The constraints are large (n ≥ 10⁵) and DP would be too slow, but a clean ordering exists.

### Problem shape signals
- A **local rule** (earliest finish, furthest reach, highest ratio) seems to always be safe.
- You can **prove** (or strongly argue) the exchange argument.
- Sorting reveals an obvious "take in this order" strategy.

### Decision flowchart
```mermaid
flowchart TD
    A[Optimization problem] --> B{Is there an obvious 'best local choice'?}
    B -->|No| Z[Probably DP / search]
    B -->|Yes| C{Can you prove it's safe (exchange argument / no regret)?}
    C -->|No / choices interact| Z2[Use DP instead]
    C -->|Yes| D{Need an ordering first?}
    D -->|Yes| E[Sort by the right key, then sweep]
    D -->|No| F[Single pass with running state]
    D --> G{Always pick the extremum available?}
    G -->|Yes| H[Greedy with a heap]
```

> ⚠️ The #1 greedy mistake is **assuming** greed works without checking. Try to break it with a small
> counterexample; if you can't, and you can argue the exchange, proceed.

---

## 🧩 Core Patterns in This Topic

### 1. Interval Scheduling (earliest finish)
- **When:** max non-overlapping intervals, min removals, min arrows.
- **Idea:** sort by **end**; greedily keep the interval that ends earliest.

### 2. Furthest-Reach / Jump
- **When:** "can you reach the end," "min jumps."
- **Idea:** track the furthest index reachable so far; extend greedily.

### 3. Greedy by Ratio / Value (sort by a key)
- **When:** fractional knapsack, assign cookies, two-pointer matching.
- **Idea:** sort by the metric that makes the local choice safe.

### 4. Greedy with a Heap (always pick the best)
- **When:** task scheduler, reorganize string, connect ropes (min cost), merge.
- **Idea:** repeatedly extract the extremum and update.

### 5. Local Exchange / Stack Greedy
- **When:** "remove k digits to minimize," "create max number."
- **Idea:** maintain a monotonic stack, popping when a later element is better.

### 6. Coverage / Partition
- **When:** partition labels, gas station, candy.
- **Idea:** extend a region until a boundary condition forces a cut.

---

## 🔧 JavaScript Implementation (greedy templates)

```javascript
// --- Interval scheduling: max non-overlapping intervals ---
function maxNonOverlapping(intervals) {
  intervals.sort((a, b) => a[1] - b[1]);     // sort by END time
  let count = 0, lastEnd = -Infinity;
  for (const [start, end] of intervals) {
    if (start >= lastEnd) { count++; lastEnd = end; } // pick earliest-finishing compatible
  }
  return count;
}

// --- Jump Game: can we reach the last index? ---
function canJump(nums) {
  let furthest = 0;
  for (let i = 0; i < nums.length; i++) {
    if (i > furthest) return false;          // can't even reach i
    furthest = Math.max(furthest, i + nums[i]);
  }
  return true;
}

// --- Greedy with a heap: connect ropes for minimum cost ---
function connectRopes(ropes) {
  const heap = new Heap((a, b) => a - b);    // min-heap
  for (const r of ropes) heap.push(r);
  let cost = 0;
  while (heap.size() > 1) {
    const a = heap.pop(), b = heap.pop();    // always combine the two smallest
    cost += a + b;
    heap.push(a + b);
  }
  return cost;
}
```

---

## ⚠️ Common Mistakes & Pitfalls

1. **Assuming greedy works without proof.** Many problems *look* greedy but aren't (0/1 knapsack,
   arbitrary coin change). Always seek a counterexample first.

2. **Wrong sort key.** Interval scheduling needs sort by **end**, not start. The key *is* the
   algorithm; the wrong key gives wrong answers.

3. **Greedy where DP is required.** If local choices constrain future ones in a non-obvious way, you
   need DP. (Coin Change with `[1,3,4]`, amount 6: greedy picks 4+1+1=3 coins, optimal is 3+3=2.)

4. **Forgetting edge conditions** in coverage problems (empty input, single element, unreachable).

5. **Not maintaining the invariant** (e.g., "furthest reach," "last end") consistently across the loop.

6. **Stack-greedy direction errors** ("remove k digits" pops while the stack top is larger than the
   current digit and budget remains).

---

## 🔗 How This Connects to Other Topics

- **Sorting** — most greedy algorithms sort first (folder 13).
- **Heaps** — "always take the best" greedy uses a priority queue (folder 16).
- **Intervals** — interval scheduling is greedy (folder 23).
- **DP** — the alternative when greedy is unsafe (folder 19).
- **Monotonic Stack** — local-exchange greedy (folder 24).
- **Two Pointers** — matching greedily on sorted data (folder 05).

---

## 📚 Prerequisites

- [Sorting](../13-sorting/01-concepts-and-patterns.md).
- [Heaps](../16-heaps-and-priority-queues/01-concepts-and-patterns.md).
- [Dynamic Programming](../19-dynamic-programming/01-concepts-and-patterns.md) — to know when greedy *fails*.

➡️ Practice: [02 · Interview Questions](./02-interview-questions.md)
