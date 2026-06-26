# Recursion & Backtracking — Advanced Topics & Extras

## 🚀 Advanced Patterns

### 1. Pruning (the difference between TLE and AC)
Cut branches that can't succeed *before* recursing: sort + `break` when a candidate exceeds the
remaining target, bound checks, feasibility tests. Pruning doesn't change worst-case Big-O but slashes
real runtime.

### 2. Constraint propagation + heuristics
For Sudoku/N-Queens, choosing the **most-constrained variable** (fewest legal options) first (MRV) and
tracking conflicts in sets gives huge speedups over naive scanning.

### 3. Memoized recursion → DP
When the search **counts** solutions or finds an **optimum** and subproblems **overlap**, cache results
by state → top-down DP (folder 19). Backtracking enumerates *all*; DP collapses overlaps.

### 4. Bitmask state
Represent "used" sets as an integer bitmask for fast set operations and as a memo key (subset DP,
Traveling Salesman, "partition to k equal subsets"). `mask | (1<<i)` to add, `mask & (1<<i)` to test.

### 5. Iterative deepening / branch and bound
For optimization with bounds, combine DFS depth limits with pruning by the best-so-far bound.

### 6. Generating in lexicographic order
Sort inputs and explore in order to emit results sorted, which also enables clean duplicate-skipping.

---

## 🧠 Edge Cases to Always Check

- **Empty input** → usually `[[]]` (one empty subset) for subsets, `[]` for letter combos.
- **Single element**.
- **All duplicates** → exercise the skip logic.
- **Target unreachable** (combination sum) → empty result, not a crash.
- **Copying the path** (`[...path]`) on record — the #1 backtracking bug.
- **Matching every `push` with a `pop`** (and `used[i]=true` with `used[i]=false`).
- **Grid bounds & revisit marking** (Word Search) — restore the cell after exploring.

---

## 🔗 Hybrid Problems

1. **Word Search II** = Backtracking + Trie (prune dead prefixes) (folder 17).
2. **Partition to K Equal Sum Subsets** = Backtracking + Bitmask DP (folders 19, 21).
3. **Palindrome Partitioning II (min cuts)** = Backtracking idea → DP for the optimum (folder 19).
4. **Combination Sum counting** = Backtracking enumeration vs DP counting (folder 19).
5. **Restore IP Addresses / Expression Add Operators** = Partition backtracking + validation (folder 03).

---

## 🎯 Google / Meta / Amazon Specific Patterns

- **Google:** N-Queens, Sudoku Solver, Expression Add Operators, Word Search II — pruning and constraint handling matter; they probe complexity and optimizations.
- **Meta:** Subsets, Permutations, Combination Sum, Generate Parentheses, Letter Combinations — the core templates, fast and bug-free.
- **Amazon:** Word Search, Combination Sum I/II, Subsets — grid DFS + dedup, with clear narration.

---

## ⏱️ Time Management in Interviews

- **Clarify (1 min):** all solutions or just one/count? duplicates in input? elements reusable? order matters?
- **State the template you'll use** ("start-index subsets," "used[] permutations," "keep-index combination sum").
- **Mention the complexity is exponential by nature** and that the small `n` constraint confirms backtracking is intended; then describe your pruning.
- **Test:** empty, single, duplicates, unreachable target.

**Say out loud:** "I'll choose, recurse, then un-choose; and I'll push a *copy* of the path so I don't store a mutating reference."

---

## 📝 Template to Memorize

The **universal backtracking skeleton**:
```javascript
const res = [], path = [];
function backtrack(start /* or state */) {
  if (isComplete()) { res.push([...path]); return; }   // COPY the path
  for (let i = start; i < choices.length; i++) {
    if (shouldSkip(i)) continue;                        // dedup / prune
    path.push(choices[i]);                              // CHOOSE
    backtrack(i + 1 /* or i to reuse */);               // EXPLORE
    path.pop();                                         // UN-CHOOSE
  }
}
backtrack(0);
```

**Duplicate skip (sorted input):** `if (i > start && a[i] === a[i-1]) continue;`

---

## 🔄 Similar Topics — How to Distinguish

| Ask | Backtracking? | Use instead | Why |
|-----|---------------|-------------|-----|
| "list **all** subsets/permutations/combos" | ✅ | — | enumerate the decision tree |
| "**count the number** of ways" with overlap | ❌ | **DP** | memoize overlapping subproblems |
| "find the **optimum** value" with overlap | ❌ | **DP / greedy** | don't enumerate all |
| "**does a path/config exist**" (grid/board) | ✅ | DFS w/ visited | search with undo |
| selections with small `n ≤ ~20` | ✅ (maybe bitmask) | — | exponential is acceptable |
| selections with large `n` | ❌ | **greedy/DP/math** | exponential won't scale |

> Rule: **"all configurations" or "does one exist" → backtracking; "how many / best value" with overlapping subproblems → DP. Small n → backtracking is fine; large n → it isn't.**

➡️ Next module: [12 · Binary Search](../12-binary-search/01-concepts-and-patterns.md)
