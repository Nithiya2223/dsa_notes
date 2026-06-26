# Dynamic Programming — Concepts & Patterns

## 🧭 What is Dynamic Programming?

**Dynamic Programming (DP)** solves a problem by breaking it into **overlapping subproblems** and
solving each subproblem **once**, storing the result. It applies when a problem has two properties:
1. **Optimal substructure** — the optimal answer is built from optimal answers to subproblems.
2. **Overlapping subproblems** — the same subproblems recur (so caching pays off).

DP is just **recursion + memory**. If naive recursion recomputes the same thing, DP caches it,
turning exponential into polynomial.

```javascript
// Naive Fibonacci: O(2^n) — recomputes fib(k) many times
// DP Fibonacci: O(n) — each fib(k) computed once
```

---

## 🖥️ How it works in memory

DP trades **space for time** by storing subproblem answers in a table (array/map). Two styles:

```
TOP-DOWN (memoization): recursion + a cache.
  fib(5)
   ├ fib(4)            cache miss → compute & store
   │  ├ fib(3) ...
   │  └ fib(2) ...
   └ fib(3)  ← CACHE HIT, returns instantly (no recomputation)

BOTTOM-UP (tabulation): fill a table from base cases upward.
  dp = [0, 1, 1, 2, 3, 5]   ← dp[i] = dp[i-1] + dp[i-2], built left to right
         0  1  2  3  4  5

SPACE OPTIMIZATION: only keep what you need.
  fib only needs the last two values → O(1) space instead of O(n).
```

**Why it's fast:** there are only `O(states)` distinct subproblems; computing each is `O(work per
state)`. Total = `states × work`. Fibonacci has n states, O(1) work each → O(n). The memory cost is
the table (O(states)), often reducible (rolling array) when each state depends only on the last few.

---

## ⚙️ Core Operations & Complexity

| Aspect | Typical | Notes |
|--------|---------|-------|
| Time | O(states × work per state) | e.g., 1D: O(n); 2D: O(n·m); knapsack: O(n·W) |
| Space (table) | O(states) | often reducible to O(last few rows/cols) |
| Top-down overhead | recursion stack O(depth) | plus the memo table |
| Bottom-up | no recursion | usually iterative, cache-friendly |

> The hardest part isn't coding — it's **defining the state** and the **recurrence**. Get those
> right and the code is mechanical.

---

## 🍎 Analogy

DP is like **filling out a tax form where later lines reference earlier ones**. You compute line 12
once, write it down, and every later line that needs it just *reads the value* instead of
recomputing. Without the form (memory), you'd redo the same arithmetic dozens of times. The
"base cases" are the lines you can fill in directly; the "recurrence" is "line N = line A + line B."

---

## 🔍 Pattern Recognition — When to Use This

### Trigger words & phrases
- "**number of ways** to…" → counting DP.
- "**minimum / maximum** cost/length/value to…" → optimization DP.
- "**can you** reach / partition / make…" → boolean DP.
- "**longest / shortest** subsequence/substring/path" → sequence DP.
- "you can **choose** to take or skip each item" → knapsack-style.
- naive recursion **recomputes** the same subproblem → memoize.
- small-ish constraints (n ≤ 1000–5000 for O(n²); n ≤ 20 for bitmask).

### Problem shape signals
- The answer depends on **subproblem answers**, and those subproblems **repeat**.
- You're making a **sequence of decisions** (include/exclude, cut here/there).
- A greedy choice **isn't safe** (local optimum ≠ global) but the structure is recursive.

### Decision flowchart
```mermaid
flowchart TD
    A[Optimization / counting / feasibility problem] --> B{Overlapping subproblems + optimal substructure?}
    B -->|No| Z[Greedy / divide & conquer / backtracking]
    B -->|Yes| C{How many changing parameters define a subproblem?}
    C -->|One index| D[1D DP: dp[i]]
    C -->|Two indices / two sequences| E[2D DP: dp[i][j]]
    C -->|Index + capacity/target| F[Knapsack: dp[i][w]]
    C -->|Interval [i, j]| G[Interval DP]
    C -->|Subset of items| H[Bitmask DP (n ≤ ~20)]
    D --> I{Depends only on last few states?}
    I -->|Yes| J[Optimize space to O(1)/O(k)]
```

---

## 🧩 Core Patterns in This Topic

### 1. 1D DP (linear sequence)
- **State:** `dp[i]` = best/ways/feasible ending at or using up to index i.
- **Examples:** Climbing Stairs, House Robber, Coin Change, LIS, Decode Ways.
```javascript
// House Robber: dp[i] = max(dp[i-1], dp[i-2] + nums[i])
let prev2 = 0, prev1 = 0;
for (const x of nums) { const cur = Math.max(prev1, prev2 + x); prev2 = prev1; prev1 = cur; }
return prev1;
```

### 2. 2D DP (grids / two sequences)
- **State:** `dp[i][j]` over two indices.
- **Examples:** Unique Paths, Edit Distance, LCS, Interleaving String.

### 3. Knapsack (choose subset under a budget)
- **State:** `dp[i][w]` using first i items with capacity w.
- **Examples:** 0/1 knapsack, Partition Equal Subset Sum, Target Sum, Coin Change (unbounded).

### 4. Sequence DP (subsequences)
- **State:** `dp[i]` over an array where you compare to earlier indices.
- **Examples:** Longest Increasing Subsequence, Longest Common Subsequence.

### 5. Interval DP
- **State:** `dp[i][j]` over a range; combine by splitting at some k.
- **Examples:** Burst Balloons, Matrix Chain, Min Cost to Merge Stones.

### 6. DP on Strings (matching)
- **State:** `dp[i][j]` over two strings' prefixes.
- **Examples:** Edit Distance, Regex/Wildcard Matching, Distinct Subsequences.

---

## 🔧 JavaScript Implementation (the DP recipe + templates)

**The 5-step DP recipe (apply to every problem):**
1. **Define the state** — what does `dp[i]` / `dp[i][j]` *mean*?
2. **Write the recurrence** — express a state in terms of smaller states.
3. **Base cases** — the smallest states you fill directly.
4. **Order of computation** — top-down (memo) or bottom-up (which states first?).
5. **Optimize space** — keep only what the recurrence needs.

```javascript
// --- Top-down (memoization) skeleton ---
function dpTopDown(n) {
  const memo = new Map();
  const solve = (state) => {
    if (isBase(state)) return baseValue(state);
    if (memo.has(state)) return memo.get(state);   // overlapping subproblem → reuse
    let best = /* combine solve(smaller states) */;
    memo.set(state, best);
    return best;
  };
  return solve(initialState);
}

// --- Bottom-up (tabulation) skeleton: Coin Change ---
function coinChange(coins, amount) {
  const dp = new Array(amount + 1).fill(Infinity);
  dp[0] = 0;                                        // base: 0 coins for amount 0
  for (let a = 1; a <= amount; a++)
    for (const c of coins)
      if (a - c >= 0) dp[a] = Math.min(dp[a], dp[a - c] + 1); // recurrence
  return dp[amount] === Infinity ? -1 : dp[amount];
}

// --- Space-optimized 1D: Fibonacci / Climbing Stairs ---
function climbStairs(n) {
  let a = 1, b = 1;                                 // ways to reach step i-2, i-1
  for (let i = 2; i <= n; i++) [a, b] = [b, a + b];
  return b;
}
```

---

## ⚠️ Common Mistakes & Pitfalls

1. **Vague state definition.** If you can't say *exactly* what `dp[i]` means in one sentence, the
   recurrence will be wrong. Define it precisely first.

2. **Wrong base cases.** `dp[0]` for "amount 0 needs 0 coins" vs "empty string matches" — get the
   smallest cases right or everything propagates wrong.

3. **Wrong iteration order.** Bottom-up must compute a state *after* all states it depends on.
   (0/1 knapsack with a 1D array must iterate capacity **descending** to avoid reusing an item.)

4. **Using DP when greedy works (or vice versa).** If a greedy choice is provably safe, DP is
   overkill; if local choices interact, greedy fails and you need DP.

5. **Forgetting to memoize** in top-down → still exponential. Always cache before returning.

6. **Off-by-one in 2D indexing** (using `dp[i-1][j-1]` with 1-based padding). Pad the table with an
   extra row/column for cleaner base cases.

---

## 🔗 How This Connects to Other Topics

- **Recursion/Backtracking** — DP = backtracking with memo when subproblems overlap (folder 11).
- **Arrays/Strings** — most DP lives on sequences (folders 02, 03).
- **Graphs** — DP on DAGs (longest path, counting paths) (folder 18).
- **Trees** — tree DP via post-order (House Robber III) (folder 14).
- **Greedy** — the alternative when a safe local choice exists (folder 20).
- **Bitmask** — subset DP for small n (folder 21).

---

## 📚 Prerequisites

- [Recursion & Memoization](../01-foundations/05-recursion-and-call-stack.md) — the foundation of top-down DP.
- [How To Think About Problems](../01-foundations/07-how-to-think-about-problems.md).
- [Recursion & Backtracking](../11-recursion-and-backtracking/01-concepts-and-patterns.md).

➡️ Practice: [02 · Interview Questions](./02-interview-questions.md)
