# Dynamic Programming — Advanced Topics & Extras

## 🚀 Advanced Patterns

### 1. The DP families (recognize the shape)
- **0/1 Knapsack:** each item once; iterate capacity **descending** in 1D. (Partition Equal Subset, Target Sum.)
- **Unbounded knapsack:** items reusable; iterate capacity **ascending**. (Coin Change, Rod Cutting.)
- **Sequence DP:** LIS, LCS, Edit Distance — `dp[i]` or `dp[i][j]` over prefixes.
- **Interval DP:** `dp[i][j]` combining by a split point k. (Burst Balloons, Matrix Chain, MCM.)
- **State-machine DP:** track discrete states per step. (Stock with cooldown/fee/k transactions.)
- **Bitmask DP:** subset as an integer key (n ≤ ~20). (TSP, Partition to K Equal Subsets.)
- **Digit DP / Tree DP / DP on DAG** — niche but recognizable shapes.

### 2. Space optimization
If `dp[i]` depends only on `dp[i-1]` (and `dp[i-2]`), drop the array to a couple variables (O(1)).
2D depending only on the previous row → keep one row (O(n)). Mention this even if you code the full table.

### 3. Top-down ↔ bottom-up
Top-down (memo) is easier to derive from the recurrence and naturally skips unreachable states;
bottom-up avoids recursion overhead and is cache-friendly. Be able to convert between them.

### 4. Reconstructing the solution
Beyond the optimal *value*, recover the actual choices by storing parent pointers or re-deriving
from the table (e.g., backtrack through Edit Distance/LCS).

### 5. Bitmask DP example (subset state)
```javascript
// dp[mask] = best over the subset 'mask'; transition by adding one more element
for (let mask = 0; mask < (1 << n); mask++)
  for (let i = 0; i < n; i++)
    if (mask & (1 << i)) { /* dp[mask] from dp[mask ^ (1<<i)] */ }
```

### 6. DP on trees and DAGs
Tree DP (post-order returning per-node states: House Robber III, Diameter). DP on a DAG after topo
sort (longest path, counting paths).

---

## 🧠 Edge Cases to Always Check

- **Empty input** → define `dp[0]` / base value (0 ways, length 0, etc.).
- **Single element**.
- **Target unreachable** (Coin Change → -1; subset sum → false).
- **Negative numbers** (Max Product Subarray needs min tracking; some knapsacks assume non-negative).
- **Iteration direction** for 0/1 vs unbounded knapsack (descending vs ascending).
- **Off-by-one** with 1-based padded tables.
- **Overflow / large counts** → counts can exceed `MAX_SAFE_INTEGER`; mention BigInt if needed.

---

## 🔗 Hybrid Problems

1. **Word Break II** = DP + Backtracking (folder 11).
2. **Burst Balloons / Matrix Chain** = Interval DP.
3. **House Robber III** = Tree DP (folder 14).
4. **Longest Increasing Subsequence** = DP + Binary Search (patience) (folder 12).
5. **Cheapest Flights Within K Stops** = DP on a graph with a state (stops) (folder 18).
6. **Partition to K Equal Sum Subsets** = Backtracking + Bitmask DP (folder 21).

---

## 🎯 Google / Meta / Amazon Specific Patterns

- **Google:** Edit Distance, Regex Matching, Burst Balloons, Interleaving String, Word Break — hard 2D/interval DP; expects clean state definitions.
- **Meta:** House Robber, Decode Ways, LCS, Stock with cooldown, Target Sum — medium DP solved fast with crisp recurrences.
- **Amazon:** Coin Change, Word Break, Partition Equal Subset Sum, Maximum Product Subarray, LIS — knapsack/sequence DP, with complexity discussion.

---

## ⏱️ Time Management in Interviews

- **Clarify (1 min):** are we counting, optimizing, or checking feasibility? constraints (size → which DP)?
- **Derive, don't memorize:** start from brute-force recursion, spot overlapping subproblems, **then** add memo → bottom-up.
- **State the state out loud:** "Let `dp[i][j]` mean…" — this is what interviewers grade.
- **Mention space optimization** even if you don't code it.
- **Test:** empty, single, unreachable target, negatives.

**Say out loud:** "There are overlapping subproblems and optimal substructure, so I'll memoize. My state is `dp[i] = …`, base case `dp[0] = …`, recurrence `dp[i] = …`."

---

## 📝 Template to Memorize

**The DP recipe:** state → recurrence → base cases → order → optimize space.

```javascript
// Top-down (derive first), then convert to bottom-up
function dp(args) {
  const memo = new Map();
  const solve = (state) => {
    if (base(state)) return baseVal(state);
    const key = encode(state);
    if (memo.has(key)) return memo.get(key);
    let ans = combine(solve(sub1), solve(sub2), ...); // the recurrence
    memo.set(key, ans);
    return ans;
  };
  return solve(start);
}
```

**Knapsack reminder:** 0/1 → capacity loop **descending**; unbounded → **ascending**.

---

## 🔄 Similar Topics — How to Distinguish

| Ask | DP? | Use instead | Why |
|-----|-----|-------------|-----|
| count/optimize with **overlapping** subproblems | ✅ DP | backtracking | memoize the overlaps |
| enumerate **all** solutions | ❌ | **backtracking** | DP gives counts/optima, not all |
| a provably safe **local** choice gives the optimum | ❌ | **greedy** | DP is overkill |
| independent halves, no overlap | ❌ | **divide & conquer** | nothing to cache |
| contiguous subarray max sum/product | ⚠️ (Kadane is DP) | running state | O(1) DP |
| shortest path weighted | ⚠️ | **Dijkstra** | specialized graph DP |

> Rule: **overlapping subproblems + optimal substructure → DP; need all solutions → backtracking; safe local choice → greedy; no overlap → divide & conquer.**

➡️ Next module: [20 · Greedy](../20-greedy/01-concepts-and-patterns.md)
