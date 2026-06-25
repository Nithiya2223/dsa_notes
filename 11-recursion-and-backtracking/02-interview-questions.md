# Recursion & Backtracking — Interview Questions

## 📊 Problem Difficulty Map

| # | Problem | Difficulty | Companies | Pattern Used |
|---|---------|------------|-----------|--------------|
| 1 | Subsets | Medium | Amazon, Meta, Google | Start-index subsets |
| 2 | Subsets II (duplicates) | Medium | Amazon, Meta | Sort + skip dup |
| 3 | Permutations | Medium | Amazon, Meta, LinkedIn | used[] flag |
| 4 | Permutations II | Medium | Amazon, Microsoft | Sort + skip dup |
| 5 | Combination Sum | Medium | Amazon, Meta | Reusable, keep index |
| 6 | Combination Sum II | Medium | Amazon | Once each + skip dup |
| 7 | Word Search | Medium | Amazon, Meta, Microsoft | Grid DFS + visited |
| 8 | Palindrome Partitioning | Medium | Amazon, Google | Partition + palindrome |
| 9 | Letter Combinations of a Phone Number | Medium | Amazon, Meta | Multi-set product |
| 10 | N-Queens | Hard | Amazon, Google | Constraint backtracking |
| 11 | Sudoku Solver | Hard | Amazon, Microsoft | Constraint backtracking |
| 12 | Generate Parentheses | Medium | Amazon, Meta | Counted backtracking |

---

## Problems

---

### 1. Subsets
**Difficulty:** Medium · **Asked at:** Amazon, Meta, Google · **LeetCode #:** 78

#### 📋 Problem Statement
Return all possible subsets (the power set) of a distinct-integer array.

#### 🔍 Pattern Recognition
- "all subsets" → backtracking with a **start index**; each node is a valid subset.

#### ⚡ Optimized Approach
**Complexity:** Time O(2ⁿ·n), Space O(n) aux.
```javascript
function solveOptimal(nums) {
  const res = [], path = [];
  const bt = (start) => {
    res.push([...path]);                 // record current subset
    for (let i = start; i < nums.length; i++) {
      path.push(nums[i]);
      bt(i + 1);
      path.pop();
    }
  };
  bt(0);
  return res;
}
```

#### 🧪 Walkthrough
`[1,2,3]` → `[], [1], [1,2], [1,2,3], [1,3], [2], [2,3], [3]`.

#### 🔁 Variations & Follow-ups
- Bitmask enumeration: iterate `0..2ⁿ-1`, include bit-set elements.

---

### 2. Subsets II
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 90

#### 📋 Problem Statement
Power set of an array that may contain duplicates; no duplicate subsets.

#### 🔍 Pattern Recognition
- "subsets with duplicates, unique results" → **sort + skip** `nums[i]===nums[i-1]` at the same level.

#### ⚡ Optimized Approach
**Complexity:** Time O(2ⁿ·n), Space O(n).
```javascript
function solveOptimal(nums) {
  nums.sort((a, b) => a - b);
  const res = [], path = [];
  const bt = (start) => {
    res.push([...path]);
    for (let i = start; i < nums.length; i++) {
      if (i > start && nums[i] === nums[i - 1]) continue; // skip dup at this level
      path.push(nums[i]);
      bt(i + 1);
      path.pop();
    }
  };
  bt(0);
  return res;
}
```

#### 🧪 Walkthrough
`[1,2,2]` → `[], [1], [1,2], [1,2,2], [2], [2,2]` (no duplicate `[1,2]`).

#### 🔁 Variations & Follow-ups
- The `i > start` (not `i > 0`) condition is the crux — it skips only *sibling* duplicates.

---

### 3. Permutations
**Difficulty:** Medium · **Asked at:** Amazon, Meta, LinkedIn · **LeetCode #:** 46

#### 📋 Problem Statement
All permutations of distinct integers.

#### 🔍 Pattern Recognition
- "all orderings" → backtracking with a `used[]` flag.

#### ⚡ Optimized Approach
**Complexity:** Time O(n!·n), Space O(n).
```javascript
function solveOptimal(nums) {
  const res = [], path = [], used = new Array(nums.length).fill(false);
  const bt = () => {
    if (path.length === nums.length) { res.push([...path]); return; }
    for (let i = 0; i < nums.length; i++) {
      if (used[i]) continue;
      used[i] = true; path.push(nums[i]);
      bt();
      path.pop(); used[i] = false;
    }
  };
  bt();
  return res;
}
```

#### 🧪 Walkthrough
`[1,2,3]` → 6 permutations starting 1.., 2.., 3...

#### 🔁 Variations & Follow-ups
- Swap-based in-place permutation avoids the `used[]` array.

---

### 4. Permutations II
**Difficulty:** Medium · **Asked at:** Amazon, Microsoft · **LeetCode #:** 47

#### 📋 Problem Statement
Permutations of an array with duplicates; unique results only.

#### 🔍 Pattern Recognition
- "permutations with duplicates" → **sort + skip** duplicate at the same level when the previous equal element is unused.

#### ⚡ Optimized Approach
**Complexity:** Time O(n!·n), Space O(n).
```javascript
function solveOptimal(nums) {
  nums.sort((a, b) => a - b);
  const res = [], path = [], used = new Array(nums.length).fill(false);
  const bt = () => {
    if (path.length === nums.length) { res.push([...path]); return; }
    for (let i = 0; i < nums.length; i++) {
      if (used[i]) continue;
      if (i > 0 && nums[i] === nums[i - 1] && !used[i - 1]) continue; // skip dup branch
      used[i] = true; path.push(nums[i]);
      bt();
      path.pop(); used[i] = false;
    }
  };
  bt();
  return res;
}
```

#### 🧪 Walkthrough
`[1,1,2]` → `[1,1,2], [1,2,1], [2,1,1]` (3, not 6).

#### 🔁 Variations & Follow-ups
- `!used[i-1]` ensures we only skip when the identical earlier element wasn't placed in this path.

---

### 5. Combination Sum
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 39

#### 📋 Problem Statement
All unique combinations of `candidates` (distinct) summing to `target`; each number reusable.

#### 🔍 Pattern Recognition
- "combinations summing to target, reusable" → backtracking, **keep the index** to allow reuse.

#### ⚡ Optimized Approach
**Complexity:** exponential, Space O(target/min).
```javascript
function solveOptimal(candidates, target) {
  const res = [], path = [];
  const bt = (start, remain) => {
    if (remain === 0) { res.push([...path]); return; }
    if (remain < 0) return;                       // prune
    for (let i = start; i < candidates.length; i++) {
      path.push(candidates[i]);
      bt(i, remain - candidates[i]);               // i, not i+1 → reuse allowed
      path.pop();
    }
  };
  bt(0, target);
  return res;
}
```

#### 🧪 Walkthrough
`candidates=[2,3,6,7], target=7` → `[[2,2,3],[7]]`.

#### 🔁 Variations & Follow-ups
- Sort candidates and `break` (not `continue`) when `candidates[i] > remain` for extra pruning.

---

### 6. Combination Sum II
**Difficulty:** Medium · **Asked at:** Amazon · **LeetCode #:** 40

#### 📋 Problem Statement
Combinations summing to target; each number used **once**; input may have duplicates; unique combos.

#### 🔍 Pattern Recognition
- "once each + duplicates" → **advance index (i+1)** + **skip duplicates at the same level**.

#### ⚡ Optimized Approach
**Complexity:** exponential, Space O(target/min).
```javascript
function solveOptimal(candidates, target) {
  candidates.sort((a, b) => a - b);
  const res = [], path = [];
  const bt = (start, remain) => {
    if (remain === 0) { res.push([...path]); return; }
    for (let i = start; i < candidates.length; i++) {
      if (i > start && candidates[i] === candidates[i - 1]) continue; // skip dup
      if (candidates[i] > remain) break;                               // prune (sorted)
      path.push(candidates[i]);
      bt(i + 1, remain - candidates[i]);                               // i+1 → once each
      path.pop();
    }
  };
  bt(0, target);
  return res;
}
```

#### 🧪 Walkthrough
`[10,1,2,7,6,1,5], target=8` → `[[1,1,6],[1,2,5],[1,7],[2,6]]`.

#### 🔁 Variations & Follow-ups
- Combines the "once each" (i+1) and "skip dup" tricks.

---

### 7. Word Search
**Difficulty:** Medium · **Asked at:** Amazon, Meta, Microsoft · **LeetCode #:** 79

#### 📋 Problem Statement
Does `word` exist as a path of adjacent cells (no reuse) in a 2D grid?

#### 🔍 Pattern Recognition
- "path spelling a word in a grid" → **DFS backtracking** with in-place visited marking.

#### ⚡ Optimized Approach
**Complexity:** Time O(m·n·4^L), Space O(L) (recursion).
```javascript
function solveOptimal(board, word) {
  const m = board.length, n = board[0].length;
  const dfs = (r, c, k) => {
    if (k === word.length) return true;
    if (r < 0 || c < 0 || r >= m || c >= n || board[r][c] !== word[k]) return false;
    const tmp = board[r][c];
    board[r][c] = '#';                       // mark visited
    const found = dfs(r+1,c,k+1) || dfs(r-1,c,k+1) || dfs(r,c+1,k+1) || dfs(r,c-1,k+1);
    board[r][c] = tmp;                        // un-mark (backtrack)
    return found;
  };
  for (let r = 0; r < m; r++)
    for (let c = 0; c < n; c++)
      if (dfs(r, c, 0)) return true;
  return false;
}
```

#### 🧪 Walkthrough
Grid with "ABCCED" → DFS from 'A' follows adjacent matching letters; restores cells on failure.

#### 🔁 Variations & Follow-ups
- Word Search II (LC 212): many words → use a **trie** to prune (folder 17).

---

### 8. Palindrome Partitioning
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 131

#### 📋 Problem Statement
Partition `s` so every substring is a palindrome; return all partitions.

#### 🔍 Pattern Recognition
- "all ways to split with a validity check" → **partition backtracking** + palindrome test.

#### ⚡ Optimized Approach
**Complexity:** Time O(n·2ⁿ), Space O(n).
```javascript
function solveOptimal(s) {
  const res = [], path = [];
  const isPal = (l, r) => { while (l < r) { if (s[l] !== s[r]) return false; l++; r--; } return true; };
  const bt = (start) => {
    if (start === s.length) { res.push([...path]); return; }
    for (let end = start; end < s.length; end++) {
      if (!isPal(start, end)) continue;       // only cut where the prefix is a palindrome
      path.push(s.slice(start, end + 1));
      bt(end + 1);
      path.pop();
    }
  };
  bt(0);
  return res;
}
```

#### 🧪 Walkthrough
`"aab"` → `[["a","a","b"], ["aa","b"]]`.

#### 🔁 Variations & Follow-ups
- Precompute a palindrome DP table to make `isPal` O(1) (folder 19).

---

### 9. Letter Combinations of a Phone Number
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 17

#### 📋 Problem Statement
Given digits 2–9, return all letter combinations (phone keypad mapping).

#### 🔍 Pattern Recognition
- "all combinations across independent choice sets" → backtracking (Cartesian product).

#### ⚡ Optimized Approach
**Complexity:** Time O(4ⁿ·n), Space O(n).
```javascript
function solveOptimal(digits) {
  if (!digits) return [];
  const map = { '2':'abc','3':'def','4':'ghi','5':'jkl','6':'mno','7':'pqrs','8':'tuv','9':'wxyz' };
  const res = [], path = [];
  const bt = (i) => {
    if (i === digits.length) { res.push(path.join('')); return; }
    for (const ch of map[digits[i]]) {
      path.push(ch);
      bt(i + 1);
      path.pop();
    }
  };
  bt(0);
  return res;
}
```

#### 🧪 Walkthrough
`"23"` → `["ad","ae","af","bd","be","bf","cd","ce","cf"]`.

#### 🔁 Variations & Follow-ups
- Iterative BFS-style building is an alternative.

---

### 10. N-Queens
**Difficulty:** Hard · **Asked at:** Amazon, Google · **LeetCode #:** 51

#### 📋 Problem Statement
Place `n` queens on an n×n board so none attack each other; return all distinct solutions.

#### 🔍 Pattern Recognition
- "place items with constraints" → **row-by-row backtracking** with column/diagonal sets for O(1) checks.

#### ⚡ Optimized Approach
**Complexity:** Time O(n!), Space O(n).
```javascript
function solveOptimal(n) {
  const res = [], cols = new Set(), diag = new Set(), anti = new Set();
  const board = Array.from({ length: n }, () => new Array(n).fill('.'));
  const bt = (r) => {
    if (r === n) { res.push(board.map(row => row.join(''))); return; }
    for (let c = 0; c < n; c++) {
      if (cols.has(c) || diag.has(r - c) || anti.has(r + c)) continue; // attacked
      cols.add(c); diag.add(r - c); anti.add(r + c); board[r][c] = 'Q';
      bt(r + 1);
      cols.delete(c); diag.delete(r - c); anti.delete(r + c); board[r][c] = '.';
    }
  };
  bt(0);
  return res;
}
```

#### 🧪 Walkthrough
n=4 → 2 solutions; the diagonal sets (`r-c`, `r+c`) make conflict checks O(1).

#### 🔁 Variations & Follow-ups
- N-Queens II (LC 52): just count solutions (drop the board reconstruction).

---

### 11. Sudoku Solver
**Difficulty:** Hard · **Asked at:** Amazon, Microsoft · **LeetCode #:** 37

#### 📋 Problem Statement
Fill a partially completed 9×9 Sudoku in place.

#### 🔍 Pattern Recognition
- "fill cells subject to row/col/box constraints" → **constraint backtracking**; try 1–9, recurse, undo.

#### ⚡ Optimized Approach
**Complexity:** exponential worst case, Space O(1) (fixed board).
```javascript
function solveOptimal(board) {
  const valid = (r, c, ch) => {
    for (let i = 0; i < 9; i++) {
      if (board[r][i] === ch || board[i][c] === ch) return false;
      const br = 3 * Math.floor(r/3) + Math.floor(i/3);
      const bc = 3 * Math.floor(c/3) + (i % 3);
      if (board[br][bc] === ch) return false;
    }
    return true;
  };
  const bt = () => {
    for (let r = 0; r < 9; r++) for (let c = 0; c < 9; c++) {
      if (board[r][c] !== '.') continue;
      for (let d = 1; d <= 9; d++) {
        const ch = String(d);
        if (!valid(r, c, ch)) continue;
        board[r][c] = ch;
        if (bt()) return true;       // recurse; if it leads to a solution, lock it in
        board[r][c] = '.';           // undo
      }
      return false;                  // no digit fits → backtrack
    }
    return true;                     // no empty cells → solved
  };
  bt();
}
```

#### 🧪 Walkthrough
Finds the first empty cell, tries valid digits, recurses; backtracks on dead ends.

#### 🔁 Variations & Follow-ups
- Pick the most-constrained cell first (MRV heuristic) for big speedups.

---

### 12. Generate Parentheses
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 22

#### 📋 Problem Statement
All valid combinations of `n` pairs of parentheses.

#### 🔍 Pattern Recognition
- "all valid sequences" → backtracking constrained by open/close counts.

#### ⚡ Optimized Approach
**Complexity:** Time O(4ⁿ/√n) (Catalan), Space O(n).
```javascript
function solveOptimal(n) {
  const res = [];
  const bt = (cur, open, close) => {
    if (cur.length === 2 * n) { res.push(cur); return; }
    if (open < n) bt(cur + '(', open + 1, close);
    if (close < open) bt(cur + ')', open, close + 1);
  };
  bt('', 0, 0);
  return res;
}
```

#### 🧪 Walkthrough
n=3 → 5 results (Catalan number C₃).

#### 🔁 Variations & Follow-ups
- The invariant `close < open` is what guarantees validity without an explicit stack check.

➡️ Next: [03 · Advanced & Extras](./03-advanced-and-extras.md)
