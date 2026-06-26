# Recursion & Backtracking — Concepts & Patterns

## 🧭 What is Backtracking?

**Backtracking** is a refined form of recursion for exploring **all candidate solutions** by building
them **incrementally** and **abandoning** ("backtracking" from) a partial candidate the moment it
can't lead to a valid solution. It's a systematic, depth-first walk of a **decision tree** where each
node is a partial choice.

The mantra: **choose → explore → un-choose.**

```javascript
function backtrack(path, choices) {
  if (isComplete(path)) { record(path); return; }
  for (const choice of choices) {
    if (!isValid(choice, path)) continue; // prune
    path.push(choice);                    // CHOOSE
    backtrack(path, nextChoices(choice)); // EXPLORE
    path.pop();                           // UN-CHOOSE (backtrack)
  }
}
```

---

## 🖥️ How it works in memory

Backtracking uses the **call stack** (recursion) plus one **shared mutable path** buffer. At any
instant, only **one root-to-leaf path** of the decision tree is "live" on the stack — depth equals the
solution length, so stack space is **O(depth)**, not O(number of solutions).

```
Decision tree for subsets of [1,2,3] (include/exclude each):

                       []
              /                  \
          [1]                     []        (choose 1 or not)
        /     \                 /     \
     [1,2]    [1]            [2]      []
     /  \     /  \           / \      / \
 [1,2,3][1,2][1,3][1]   [2,3][2]  [3] []

The recursion descends one branch fully (DFS), records the leaf,
then POPS back up (un-choose) to try the next branch.
Call stack depth ≤ n  ->  O(n) auxiliary (excluding the output).
```

**Why the `pop()` matters:** the `path` array is shared across the whole search to save memory.
After exploring a branch you must **undo** the last choice so the buffer reflects the parent state
for the next sibling branch. Forgetting it corrupts every subsequent branch.

---

## ⚙️ Core Operations & Complexity

| Problem family | Time | Space (aux) | Why |
|----------------|------|-------------|-----|
| Subsets | O(2ⁿ · n) | O(n) | 2ⁿ subsets, O(n) to copy each |
| Permutations | O(n! · n) | O(n) | n! orderings |
| Combinations C(n,k) | O(C(n,k) · k) | O(k) | choose-k enumerations |
| Combination Sum | exponential | O(target/min) | depends on branching |
| N-Queens | O(n!) | O(n) | column/diagonal pruning |
| Word Search | O(m·n·4^L) | O(L) | grid DFS with length L |

> Backtracking is inherently **exponential/factorial** — that's expected. The art is **pruning** to
> cut branches early, and the constraint `n ≤ 12–20` is the tell that backtracking is intended.

---

## 🍎 Analogy

Backtracking is **exploring a maze with a ball of string**. At each junction you pick a path and
unspool string as you go. When you hit a dead end, you **follow the string back** to the last
junction (un-choose) and try a different path. You never carry a separate map for every route — you
reuse the one string, winding and unwinding it. The string is your shared `path`; rewinding is the
`pop()`.

---

## 🔍 Pattern Recognition — When to Use This

### Trigger words & phrases
- "**all** subsets / permutations / combinations" → backtracking.
- "**generate all** valid …" → backtracking.
- "find **all** ways / paths / partitions" → backtracking.
- "place N items subject to constraints" (N-Queens, Sudoku) → constraint backtracking.
- "does a path exist in a grid spelling…" (Word Search) → grid DFS backtracking.
- small constraints (`n ≤ ~12–20`) hinting exponential is acceptable.

### Problem shape signals
- The answer is a **collection of all valid configurations**, not a single optimized number (that'd be DP/greedy).
- You build a solution **one decision at a time**, and choices constrain later choices.

### Decision flowchart
```mermaid
flowchart TD
    A[Problem asks for ALL configurations?] -->|No, just count/optimum| Z[Likely DP or Greedy]
    A -->|Yes| B{Order matters?}
    B -->|Yes (arrangements)| C[Permutations template]
    B -->|No (selections)| D{Each element used at most once?}
    D -->|Yes, any size| E[Subsets / Combinations: start index]
    D -->|Reusable elements| F[Combination Sum: don't advance index]
    A --> G{Grid/board with constraints?}
    G -->|Yes| H[Place + validate + undo: N-Queens / Sudoku / Word Search]
```

---

## 🧩 Core Patterns in This Topic

### 1. Subsets (include/exclude or start-index)
- **When:** "all subsets / power set."
- **Template:** at each `start`, record the current path, then branch on each later element.
  ```javascript
  function subsets(nums) {
    const res = [], path = [];
    const bt = (start) => {
      res.push([...path]);                 // every node is a valid subset
      for (let i = start; i < nums.length; i++) {
        path.push(nums[i]);
        bt(i + 1);                          // advance: each element once
        path.pop();
      }
    };
    bt(0);
    return res;
  }
  ```

### 2. Permutations (used[] flag)
- **When:** "all orderings."
- **Template:** track which elements are used; pick any unused one each level.

### 3. Combinations / Combination Sum
- **When:** choose k, or reach a target sum.
- **Key:** advance index (`i+1`) if each element is used once; keep index (`i`) if reusable.

### 4. Partitioning
- **When:** "split string into palindromes," "restore IP addresses."
- **Template:** try each cut point; validate the piece; recurse on the rest.

### 5. Grid / Board Backtracking
- **When:** N-Queens, Sudoku, Word Search.
- **Template:** place a value, validate constraints, recurse, undo on failure.

### 6. Duplicate Handling
- **When:** input has duplicates and outputs must be unique.
- **Key:** **sort**, then skip `nums[i] === nums[i-1]` at the same recursion level.

---

## 🔧 JavaScript Implementation (the universal templates)

```javascript
// --- Subsets (power set) ---
function subsets(nums) {
  const res = [], path = [];
  const bt = (start) => {
    res.push([...path]);
    for (let i = start; i < nums.length; i++) {
      path.push(nums[i]);
      bt(i + 1);
      path.pop();             // un-choose
    }
  };
  bt(0);
  return res;
}

// --- Permutations ---
function permute(nums) {
  const res = [], path = [], used = new Array(nums.length).fill(false);
  const bt = () => {
    if (path.length === nums.length) { res.push([...path]); return; }
    for (let i = 0; i < nums.length; i++) {
      if (used[i]) continue;
      used[i] = true; path.push(nums[i]);
      bt();
      path.pop(); used[i] = false;   // un-choose
    }
  };
  bt();
  return res;
}

// --- Combination Sum (reusable elements) ---
function combinationSum(candidates, target) {
  const res = [], path = [];
  const bt = (start, remain) => {
    if (remain === 0) { res.push([...path]); return; }
    if (remain < 0) return;                    // prune: overshot
    for (let i = start; i < candidates.length; i++) {
      path.push(candidates[i]);
      bt(i, remain - candidates[i]);            // i (not i+1): can reuse same element
      path.pop();
    }
  };
  bt(0, target);
  return res;
}
```

---

## ⚠️ Common Mistakes & Pitfalls

1. **Forgetting to un-choose (`pop()` / reset `used`).** The shared path leaks state into sibling
   branches, producing garbage. Every `push` needs a matching `pop`.

2. **Pushing a reference instead of a copy.** `res.push(path)` stores the *same* array that you keep
   mutating → all entries end up identical/empty. Use `res.push([...path])`.

3. **Wrong index advance.** `i+1` = each element once; `i` = reusable. Mixing them duplicates or
   omits solutions.

4. **Not handling duplicates.** Without sorting + skipping `nums[i]===nums[i-1]` at the same level,
   you emit duplicate subsets/permutations.

5. **Missing or wrong base case** → infinite recursion or recording incomplete solutions.

6. **No pruning.** Failing to cut hopeless branches early (e.g., `remain < 0`) can make a feasible
   problem time out.

---

## 🔗 How This Connects to Other Topics

- **Recursion / Call Stack** — backtracking is structured recursion (folder 01/05).
- **Trees / Graphs** — DFS is backtracking over a graph; the decision tree is a tree (folders 14, 18).
- **Dynamic Programming** — when subproblems overlap and you want a *count/optimum* (not all), memoize → DP (folder 19).
- **Strings** — partitioning, letter combinations (folder 03).
- **Bit Manipulation** — subsets can be enumerated via bitmasks (folder 21).

---

## 📚 Prerequisites

- [Recursion & the Call Stack](../01-foundations/05-recursion-and-call-stack.md).
- [Iteration vs Recursion](../01-foundations/06-iteration-vs-recursion.md).
- [How To Think About Problems](../01-foundations/07-how-to-think-about-problems.md).

➡️ Practice: [02 · Interview Questions](./02-interview-questions.md)
