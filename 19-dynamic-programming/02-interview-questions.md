# Dynamic Programming — Interview Questions

## 📊 Problem Difficulty Map

| # | Problem | Difficulty | Companies | Pattern |
|---|---------|------------|-----------|---------|
| 1 | Climbing Stairs | Easy | Amazon, Adobe | 1D DP |
| 2 | Min Cost Climbing Stairs | Easy | Amazon | 1D DP |
| 3 | House Robber | Medium | Amazon, Meta | 1D DP |
| 4 | House Robber II | Medium | Amazon | 1D DP (circular) |
| 5 | Longest Palindromic Substring | Medium | Amazon, Microsoft | 2D / expand |
| 6 | Palindromic Substrings | Medium | Amazon, Meta | 2D / expand |
| 7 | Decode Ways | Medium | Amazon, Meta | 1D DP |
| 8 | Coin Change | Medium | Amazon, Google | Unbounded knapsack |
| 9 | Maximum Product Subarray | Medium | Amazon, LinkedIn | Running max/min |
| 10 | Word Break | Medium | Amazon, Google | 1D DP + dict |
| 11 | Longest Increasing Subsequence | Medium | Amazon, Microsoft | Sequence DP / patience |
| 12 | Partition Equal Subset Sum | Medium | Amazon, Meta | 0/1 knapsack |
| 13 | Target Sum | Medium | Amazon, Meta | Subset-sum DP |
| 14 | Interleaving String | Medium | Amazon, Google | 2D DP |
| 15 | Edit Distance | Hard | Amazon, Google | 2D string DP |
| 16 | Distinct Subsequences | Hard | Amazon | 2D string DP |
| 17 | Burst Balloons | Hard | Amazon, Google | Interval DP |
| 18 | Regular Expression Matching | Hard | Amazon, Google, Meta | 2D string DP |
| 19 | Longest Common Subsequence | Medium | Amazon, Google | 2D string DP |
| 20 | Best Time to Buy/Sell Stock with Cooldown | Medium | Amazon, Google | State machine DP |

---

## Problems

---

### 1. Climbing Stairs
**Difficulty:** Easy · **LeetCode #:** 70
#### 📋 Problem Statement
n steps; climb 1 or 2 at a time. How many distinct ways to the top?
#### 🔍 Pattern Recognition
- "number of ways with +1/+2 steps" → `dp[i] = dp[i-1] + dp[i-2]` (Fibonacci).
#### ⚡ Optimized Approach — Time O(n), Space O(1)
```javascript
function solveOptimal(n) {
  let a = 1, b = 1;             // ways to reach step i-2 and i-1
  for (let i = 2; i <= n; i++) [a, b] = [b, a + b];
  return b;
}
```
#### 🧪 Walkthrough
n=4 → 1,2,3,5 → **5** ways.
#### 🔁 Variations
- Steps of size 1..k → sum of last k. Min cost variant → problem 2.

---

### 2. Min Cost Climbing Stairs
**Difficulty:** Easy · **LeetCode #:** 746
#### 📋 Problem Statement
`cost[i]` to step on stair i; start at 0 or 1; reach the top paying min total.
#### 🔍 Pattern Recognition
- "min cost reaching the top" → `dp[i] = cost[i] + min(dp[i-1], dp[i-2])`.
#### ⚡ Optimized Approach — Time O(n), Space O(1)
```javascript
function solveOptimal(cost) {
  let a = 0, b = 0;            // min cost to reach steps i-2, i-1
  for (let i = 2; i <= cost.length; i++)
    [a, b] = [b, Math.min(b + cost[i-1], a + cost[i-2])];
  return b;
}
```
#### 🧪 Walkthrough
`[10,15,20]` → **15** (start at 1, step to top).
#### 🔁 Variations
- Same recurrence shape as House Robber.

---

### 3. House Robber
**Difficulty:** Medium · **LeetCode #:** 198
#### 📋 Problem Statement
Max sum of non-adjacent houses.
#### 🔍 Pattern Recognition
- "max with no two adjacent" → `dp[i] = max(dp[i-1], dp[i-2] + nums[i])`.
#### ⚡ Optimized Approach — Time O(n), Space O(1)
```javascript
function solveOptimal(nums) {
  let prev2 = 0, prev1 = 0;
  for (const x of nums) { const cur = Math.max(prev1, prev2 + x); prev2 = prev1; prev1 = cur; }
  return prev1;
}
```
#### 🧪 Walkthrough
`[2,7,9,3,1]` → **12** (2+9+1).
#### 🔁 Variations
- Circular houses → problem 4. Tree → House Robber III (folder 14).

---

### 4. House Robber II
**Difficulty:** Medium · **LeetCode #:** 213
#### 📋 Problem Statement
Houses in a circle (first and last adjacent). Max non-adjacent sum.
#### 🔍 Pattern Recognition
- "circular" → run linear House Robber twice: exclude first, or exclude last; take the max.
#### ⚡ Optimized Approach — Time O(n), Space O(1)
```javascript
function solveOptimal(nums) {
  if (nums.length === 1) return nums[0];
  const rob = (arr) => { let p2 = 0, p1 = 0; for (const x of arr) { const c = Math.max(p1, p2 + x); p2 = p1; p1 = c; } return p1; };
  return Math.max(rob(nums.slice(1)), rob(nums.slice(0, -1)));
}
```
#### 🧪 Walkthrough
`[2,3,2]` → **3** (can't take both 2s since circular).
#### 🔁 Variations
- The "split into two linear cases" trick recurs in circular-array DP.

---

### 5. Longest Palindromic Substring
**Difficulty:** Medium · **LeetCode #:** 5
#### 📋 Problem Statement
Longest substring that is a palindrome.
#### 🔍 Pattern Recognition
- "longest palindrome" → **expand around centers** (O(1) space) or 2D `dp[i][j]`.
#### ⚡ Optimized Approach — Time O(n²), Space O(1)
```javascript
function solveOptimal(s) {
  let start = 0, maxLen = 0;
  const expand = (l, r) => { while (l >= 0 && r < s.length && s[l] === s[r]) { l--; r++; }
    if (r - l - 1 > maxLen) { maxLen = r - l - 1; start = l + 1; } };
  for (let i = 0; i < s.length; i++) { expand(i, i); expand(i, i + 1); }
  return s.slice(start, start + maxLen);
}
```
#### 🧪 Walkthrough
`"babad"` → "bab" (or "aba").
#### 🔁 Variations
- Count them → problem 6. O(n) Manacher exists.

---

### 6. Palindromic Substrings
**Difficulty:** Medium · **LeetCode #:** 647
#### 📋 Problem Statement
Count palindromic substrings.
#### 🔍 Pattern Recognition
- "count palindromes" → expand around each center, counting each valid expansion.
#### ⚡ Optimized Approach — Time O(n²), Space O(1)
```javascript
function solveOptimal(s) {
  let count = 0;
  const expand = (l, r) => { while (l >= 0 && r < s.length && s[l] === s[r]) { count++; l--; r++; } };
  for (let i = 0; i < s.length; i++) { expand(i, i); expand(i, i + 1); }
  return count;
}
```
#### 🧪 Walkthrough
`"aaa"` → "a","a","a","aa","aa","aaa" = **6**.
#### 🔁 Variations
- Same centers as problem 5, counting instead of max.

---

### 7. Decode Ways
**Difficulty:** Medium · **LeetCode #:** 91
#### 📋 Problem Statement
Digits → letters (A=1..Z=26). How many decodings? ('0' is tricky.)
#### 🔍 Pattern Recognition
- "ways to decode with 1- or 2-digit choices" → `dp[i] = (valid 1-digit? dp[i-1]) + (valid 2-digit? dp[i-2])`.
#### ⚡ Optimized Approach — Time O(n), Space O(1)
```javascript
function solveOptimal(s) {
  if (s[0] === '0') return 0;
  let prev2 = 1, prev1 = 1;
  for (let i = 1; i < s.length; i++) {
    let cur = 0;
    if (s[i] !== '0') cur += prev1;                       // single digit 1-9
    const two = +s.slice(i - 1, i + 1);
    if (two >= 10 && two <= 26) cur += prev2;             // valid two-digit 10-26
    prev2 = prev1; prev1 = cur;
  }
  return prev1;
}
```
#### 🧪 Walkthrough
`"226"` → "BZ","VF","BBF" = **3**.
#### 🔁 Variations
- '0' must pair with a preceding 1 or 2 or it's invalid.

---

### 8. Coin Change
**Difficulty:** Medium · **LeetCode #:** 322
#### 📋 Problem Statement
Fewest coins to make `amount` (coins reusable); -1 if impossible.
#### 🔍 Pattern Recognition
- "fewest items to reach a target, unlimited supply" → **unbounded knapsack**, `dp[a] = min over coins(dp[a-c]+1)`.
#### ⚡ Optimized Approach — Time O(amount·coins), Space O(amount)
```javascript
function solveOptimal(coins, amount) {
  const dp = new Array(amount + 1).fill(Infinity);
  dp[0] = 0;
  for (let a = 1; a <= amount; a++)
    for (const c of coins) if (a - c >= 0) dp[a] = Math.min(dp[a], dp[a - c] + 1);
  return dp[amount] === Infinity ? -1 : dp[amount];
}
```
#### 🧪 Walkthrough
`coins=[1,2,5], amount=11` → **3** (5+5+1).
#### 🔁 Variations
- Count ways → Coin Change II (order of loops matters!).

---

### 9. Maximum Product Subarray
**Difficulty:** Medium · **LeetCode #:** 152
#### 📋 Problem Statement
Max product of a contiguous subarray.
#### 🔍 Pattern Recognition
- "max product, negatives flip sign" → track running **max and min**.
#### ⚡ Optimized Approach — Time O(n), Space O(1)
```javascript
function solveOptimal(nums) {
  let curMax = nums[0], curMin = nums[0], best = nums[0];
  for (let i = 1; i < nums.length; i++) {
    const x = nums[i];
    if (x < 0) [curMax, curMin] = [curMin, curMax];
    curMax = Math.max(x, curMax * x);
    curMin = Math.min(x, curMin * x);
    best = Math.max(best, curMax);
  }
  return best;
}
```
#### 🧪 Walkthrough
`[2,3,-2,4]` → **6**.
#### 🔁 Variations
- The min must be tracked because two negatives make a positive.

---

### 10. Word Break
**Difficulty:** Medium · **LeetCode #:** 139
#### 📋 Problem Statement
Can `s` be segmented into dictionary words?
#### 🔍 Pattern Recognition
- "can split into valid pieces" → `dp[i]` = is `s[0..i)` segmentable; check each cut j with `dp[j] && dict.has(s[j..i))`.
#### ⚡ Optimized Approach — Time O(n²·L), Space O(n)
```javascript
function solveOptimal(s, wordDict) {
  const words = new Set(wordDict);
  const dp = new Array(s.length + 1).fill(false);
  dp[0] = true;                                        // empty prefix is segmentable
  for (let i = 1; i <= s.length; i++)
    for (let j = 0; j < i; j++)
      if (dp[j] && words.has(s.slice(j, i))) { dp[i] = true; break; }
  return dp[s.length];
}
```
#### 🧪 Walkthrough
`s="leetcode", dict=["leet","code"]` → dp[4]=true via "leet", dp[8]=true via "code" → true.
#### 🔁 Variations
- Word Break II (return all sentences) → DP + backtracking.

---

### 11. Longest Increasing Subsequence
**Difficulty:** Medium · **LeetCode #:** 300
#### 📋 Problem Statement
Length of the longest strictly increasing subsequence.
#### 🔍 Pattern Recognition
- "longest increasing subsequence" → O(n²) DP, or **patience sorting** + binary search for O(n log n).
#### ⚡ Optimized Approach (patience, O(n log n))
```javascript
function solveOptimal(nums) {
  const tails = [];                       // tails[k] = smallest tail of an increasing subseq of length k+1
  for (const x of nums) {
    let lo = 0, hi = tails.length;
    while (lo < hi) { const mid = (lo + hi) >> 1; if (tails[mid] < x) lo = mid + 1; else hi = mid; }
    tails[lo] = x;                        // replace or append
  }
  return tails.length;
}
```
#### 🧪 Walkthrough
`[10,9,2,5,3,7,101,18]` → **4** ([2,3,7,18] or [2,5,7,101]).
#### 🔁 Variations
- O(n²) DP: `dp[i] = 1 + max(dp[j]) for j<i, nums[j]<nums[i]`.

---

### 12. Partition Equal Subset Sum
**Difficulty:** Medium · **LeetCode #:** 416
#### 📋 Problem Statement
Can the array be split into two subsets of equal sum?
#### 🔍 Pattern Recognition
- "subset summing to total/2" → **0/1 knapsack** boolean DP.
#### ⚡ Optimized Approach — Time O(n·sum), Space O(sum)
```javascript
function solveOptimal(nums) {
  const total = nums.reduce((a, b) => a + b, 0);
  if (total % 2) return false;
  const target = total / 2;
  const dp = new Array(target + 1).fill(false);
  dp[0] = true;
  for (const x of nums)
    for (let s = target; s >= x; s--) dp[s] = dp[s] || dp[s - x]; // iterate DESC (0/1)
  return dp[target];
}
```
#### 🧪 Walkthrough
`[1,5,11,5]` → target 11 reachable (5+5+1) → true.
#### 🔁 Variations
- Descending capacity loop prevents reusing an item (0/1, not unbounded).

---

### 13. Target Sum
**Difficulty:** Medium · **LeetCode #:** 494
#### 📋 Problem Statement
Assign +/- to each number; count ways to reach `target`.
#### 🔍 Pattern Recognition
- "count ± assignments reaching target" → reduce to **subset-sum count**: subset P with sum `(total+target)/2`.
#### ⚡ Optimized Approach — Time O(n·sum), Space O(sum)
```javascript
function solveOptimal(nums, target) {
  const total = nums.reduce((a, b) => a + b, 0);
  if (Math.abs(target) > total || (total + target) % 2) return 0;
  const s = (total + target) / 2;
  const dp = new Array(s + 1).fill(0);
  dp[0] = 1;
  for (const x of nums)
    for (let j = s; j >= x; j--) dp[j] += dp[j - x]; // count subsets
  return dp[s];
}
```
#### 🧪 Walkthrough
`nums=[1,1,1,1,1], target=3` → **5** ways.
#### 🔁 Variations
- The +/- → subset-sum reduction is a classic trick.

---

### 14. Interleaving String
**Difficulty:** Medium · **LeetCode #:** 97
#### 📋 Problem Statement
Is `s3` an interleaving of `s1` and `s2`?
#### 🔍 Pattern Recognition
- "interleaving of two strings" → 2D DP `dp[i][j]` = can s3[0..i+j) be formed from s1[0..i)+s2[0..j).
#### ⚡ Optimized Approach — Time O(m·n), Space O(n)
```javascript
function solveOptimal(s1, s2, s3) {
  const m = s1.length, n = s2.length;
  if (m + n !== s3.length) return false;
  const dp = new Array(n + 1).fill(false);
  for (let i = 0; i <= m; i++)
    for (let j = 0; j <= n; j++) {
      if (i === 0 && j === 0) dp[j] = true;
      else dp[j] = (i > 0 && dp[j] && s1[i-1] === s3[i+j-1]) ||
                   (j > 0 && dp[j-1] && s2[j-1] === s3[i+j-1]);
    }
  return dp[n];
}
```
#### 🧪 Walkthrough
`s1="aab", s2="axy", s3="aaxaby"` → true.
#### 🔁 Variations
- The length check `m+n===len(s3)` is a quick prune.

---

### 15. Edit Distance
**Difficulty:** Hard · **LeetCode #:** 72
#### 📋 Problem Statement
Min insert/delete/replace operations to turn `word1` into `word2`.
#### 🔍 Pattern Recognition
- "min edits between two strings" → 2D DP `dp[i][j]` over prefixes.
#### ⚡ Optimized Approach — Time O(m·n), Space O(m·n)
```javascript
function solveOptimal(a, b) {
  const m = a.length, n = b.length;
  const dp = Array.from({ length: m + 1 }, () => new Array(n + 1).fill(0));
  for (let i = 0; i <= m; i++) dp[i][0] = i;          // delete all of a
  for (let j = 0; j <= n; j++) dp[0][j] = j;          // insert all of b
  for (let i = 1; i <= m; i++)
    for (let j = 1; j <= n; j++)
      dp[i][j] = a[i-1] === b[j-1]
        ? dp[i-1][j-1]                                  // match: no op
        : 1 + Math.min(dp[i-1][j-1], dp[i-1][j], dp[i][j-1]); // replace, delete, insert
  return dp[m][n];
}
```
#### 🧪 Walkthrough
`"horse" → "ros"` → **3**.
#### 🔁 Variations
- LCS (problem 19) is a cousin; one-edit-distance is a simpler check.

---

### 16. Distinct Subsequences
**Difficulty:** Hard · **LeetCode #:** 115
#### 📋 Problem Statement
Count distinct subsequences of `s` equal to `t`.
#### 🔍 Pattern Recognition
- "count subsequences matching t" → 2D DP `dp[i][j]` = ways to form t[0..j) from s[0..i).
#### ⚡ Optimized Approach — Time O(m·n), Space O(n)
```javascript
function solveOptimal(s, t) {
  const n = t.length;
  const dp = new Array(n + 1).fill(0);
  dp[0] = 1;                                           // empty t matched one way
  for (const ch of s)
    for (let j = n; j >= 1; j--)                        // iterate DESC to not reuse this s char
      if (ch === t[j-1]) dp[j] += dp[j-1];
  return dp[n];
}
```
#### 🧪 Walkthrough
`s="rabbbit", t="rabbit"` → **3**.
#### 🔁 Variations
- Descending j avoids counting one s-char twice.

---

### 17. Burst Balloons
**Difficulty:** Hard · **LeetCode #:** 312
#### 📋 Problem Statement
Burst balloons for `nums[l]*nums[i]*nums[r]` coins; maximize total.
#### 🔍 Pattern Recognition
- "optimal order to combine over an interval" → **interval DP**; pick the **last** balloon to burst in each range.
#### ⚡ Optimized Approach — Time O(n³), Space O(n²)
```javascript
function solveOptimal(nums) {
  const a = [1, ...nums, 1];                           // pad with virtual 1s
  const n = a.length;
  const dp = Array.from({ length: n }, () => new Array(n).fill(0));
  for (let len = 2; len < n; len++)                     // window length between boundaries
    for (let l = 0; l + len < n; l++) {
      const r = l + len;
      for (let i = l + 1; i < r; i++)                   // i = last balloon burst in (l, r)
        dp[l][r] = Math.max(dp[l][r], dp[l][i] + a[l]*a[i]*a[r] + dp[i][r]);
    }
  return dp[0][n - 1];
}
```
#### 🧪 Walkthrough
`[3,1,5,8]` → **167**.
#### 🔁 Variations
- "Last to burst" (not first) is the key reframing that decouples subproblems.

---

### 18. Regular Expression Matching
**Difficulty:** Hard · **LeetCode #:** 10
#### 📋 Problem Statement
Match `s` against pattern `p` with `.` (any char) and `*` (zero or more of the preceding).
#### 🔍 Pattern Recognition
- "wildcard/regex matching" → 2D DP `dp[i][j]` over prefixes; `*` allows zero or more.
#### ⚡ Optimized Approach — Time O(m·n), Space O(m·n)
```javascript
function solveOptimal(s, p) {
  const m = s.length, n = p.length;
  const dp = Array.from({ length: m + 1 }, () => new Array(n + 1).fill(false));
  dp[0][0] = true;
  for (let j = 1; j <= n; j++) if (p[j-1] === '*') dp[0][j] = dp[0][j-2]; // a* matches empty
  for (let i = 1; i <= m; i++)
    for (let j = 1; j <= n; j++) {
      if (p[j-1] === '*') {
        dp[i][j] = dp[i][j-2] ||                        // zero of preceding
          ((p[j-2] === '.' || p[j-2] === s[i-1]) && dp[i-1][j]); // one more of preceding
      } else if (p[j-1] === '.' || p[j-1] === s[i-1]) {
        dp[i][j] = dp[i-1][j-1];
      }
    }
  return dp[m][n];
}
```
#### 🧪 Walkthrough
`s="aab", p="c*a*b"` → true (c* → empty, a* → "aa", b → "b").
#### 🔁 Variations
- Wildcard Matching (LC 44, `?`/`*`) is a simpler cousin.

---

### 19. Longest Common Subsequence
**Difficulty:** Medium · **LeetCode #:** 1143
#### 📋 Problem Statement
Length of the longest subsequence common to both strings.
#### 🔍 Pattern Recognition
- "longest common subsequence" → 2D DP; match → diagonal+1, else max of dropping one char.
#### ⚡ Optimized Approach — Time O(m·n), Space O(n)
```javascript
function solveOptimal(a, b) {
  const m = a.length, n = b.length;
  let prev = new Array(n + 1).fill(0);
  for (let i = 1; i <= m; i++) {
    const cur = new Array(n + 1).fill(0);
    for (let j = 1; j <= n; j++)
      cur[j] = a[i-1] === b[j-1] ? prev[j-1] + 1 : Math.max(prev[j], cur[j-1]);
    prev = cur;
  }
  return prev[n];
}
```
#### 🧪 Walkthrough
`"abcde", "ace"` → **3** ("ace").
#### 🔁 Variations
- Longest Common Substring (contiguous) resets on mismatch.

---

### 20. Best Time to Buy and Sell Stock with Cooldown
**Difficulty:** Medium · **LeetCode #:** 309
#### 📋 Problem Statement
Unlimited transactions, but a 1-day cooldown after selling. Max profit.
#### 🔍 Pattern Recognition
- "buy/sell with states and cooldown" → **state-machine DP**: hold / sold / rest.
#### ⚡ Optimized Approach — Time O(n), Space O(1)
```javascript
function solveOptimal(prices) {
  let hold = -Infinity, sold = 0, rest = 0;
  for (const p of prices) {
    const prevSold = sold;
    sold = hold + p;                       // sell today
    hold = Math.max(hold, rest - p);       // keep holding or buy today (after a rest day)
    rest = Math.max(rest, prevSold);       // rest (cooldown carries the prior sold profit)
  }
  return Math.max(sold, rest);
}
```
#### 🧪 Walkthrough
`[1,2,3,0,2]` → **3** (buy 1, sell 2, cooldown, buy 0, sell 2).
#### 🔁 Variations
- With a fee (LC 714) or at most k transactions (LC 188) — same state-machine family.

➡️ Next: [03 · Advanced & Extras](./03-advanced-and-extras.md)
