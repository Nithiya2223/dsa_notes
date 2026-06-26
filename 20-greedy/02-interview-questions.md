# Greedy — Interview Questions

## 📊 Problem Difficulty Map

| # | Problem | Difficulty | Companies | Pattern Used |
|---|---------|------------|-----------|--------------|
| 1 | Jump Game | Medium | Amazon, Meta | Furthest reach |
| 2 | Jump Game II | Medium | Amazon, Google | BFS-style greedy |
| 3 | Gas Station | Medium | Amazon, Google | Running tank |
| 4 | Hand of Straights | Medium | Google | Sort + greedy groups |
| 5 | Merge Triplets to Form Target | Medium | Amazon | Filter + OR-combine |
| 6 | Partition Labels | Medium | Amazon, Meta | Last-occurrence coverage |
| 7 | Valid Parenthesis String | Medium | Amazon, Google | Range of open count |
| 8 | Candy | Hard | Amazon, Microsoft | Two-pass greedy |

---

## Problems

---

### 1. Jump Game
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 55

#### 📋 Problem Statement
`nums[i]` is the max jump length from i. Can you reach the last index?

#### 🔍 Pattern Recognition
- "can you reach the end" → greedy **furthest-reach**.

#### 🐌 Brute Force
DP/recursion trying every jump → O(n²) or worse.

#### ⚡ Optimized Approach — Time O(n), Space O(1)
**Key Insight:** track the furthest index reachable; if i ever exceeds it, you're stuck.
```javascript
function solveOptimal(nums) {
  let furthest = 0;
  for (let i = 0; i < nums.length; i++) {
    if (i > furthest) return false;
    furthest = Math.max(furthest, i + nums[i]);
  }
  return true;
}
```

#### 🧪 Walkthrough
`[2,3,1,1,4]` → reach grows 2,4,... → reaches end → true. `[3,2,1,0,4]` → stuck at index 3 → false.

#### 🔁 Variations & Follow-ups
- Min jumps → problem 2.

---

### 2. Jump Game II
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 45

#### 📋 Problem Statement
Minimum number of jumps to reach the last index (guaranteed reachable).

#### 🔍 Pattern Recognition
- "min jumps" → greedy BFS-by-levels: extend the current jump's reach.

#### ⚡ Optimized Approach — Time O(n), Space O(1)
**Key Insight:** treat each "jump range" as a BFS level; when you exhaust the current range's end, take a jump.
```javascript
function solveOptimal(nums) {
  let jumps = 0, curEnd = 0, furthest = 0;
  for (let i = 0; i < nums.length - 1; i++) {
    furthest = Math.max(furthest, i + nums[i]);
    if (i === curEnd) { jumps++; curEnd = furthest; } // must jump now
  }
  return jumps;
}
```

#### 🧪 Walkthrough
`[2,3,1,1,4]` → **2** jumps (index 0→1→4).

#### 🔁 Variations & Follow-ups
- This is implicit BFS on the reachability graph.

---

### 3. Gas Station
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 134

#### 📋 Problem Statement
Circular route; `gas[i]`/`cost[i]` at each station. Find a start index to complete the loop, or -1.

#### 🔍 Pattern Recognition
- "circular trip feasibility" → greedy: if total gas ≥ total cost, a unique start exists; reset start when the running tank goes negative.

#### ⚡ Optimized Approach — Time O(n), Space O(1)
**Key Insight:** if the tank dips below 0 at i, no station in `[start..i]` can be the answer → start at i+1.
```javascript
function solveOptimal(gas, cost) {
  let total = 0, tank = 0, start = 0;
  for (let i = 0; i < gas.length; i++) {
    const diff = gas[i] - cost[i];
    total += diff;
    tank += diff;
    if (tank < 0) { start = i + 1; tank = 0; } // can't start before i+1
  }
  return total >= 0 ? start : -1;
}
```

#### 🧪 Walkthrough
`gas=[1,2,3,4,5], cost=[3,4,5,1,2]` → start **3**.

#### 🔁 Variations & Follow-ups
- The proof: failures before i can't be the start; total ≥ 0 guarantees a solution.

---

### 4. Hand of Straights
**Difficulty:** Medium · **Asked at:** Google · **LeetCode #:** 846

#### 📋 Problem Statement
Can the hand be rearranged into groups of `groupSize` consecutive cards?

#### 🔍 Pattern Recognition
- "consecutive groups" → greedy: always start a group from the **smallest** remaining card.

#### ⚡ Optimized Approach — Time O(n log n), Space O(n)
```javascript
function solveOptimal(hand, groupSize) {
  if (hand.length % groupSize !== 0) return false;
  const count = new Map();
  for (const c of hand) count.set(c, (count.get(c) || 0) + 1);
  const keys = [...count.keys()].sort((a, b) => a - b);
  for (const start of keys) {
    const need = count.get(start);
    if (need > 0) {
      for (let c = start; c < start + groupSize; c++) {
        if ((count.get(c) || 0) < need) return false; // not enough to extend the group
        count.set(c, count.get(c) - need);
      }
    }
  }
  return true;
}
```

#### 🧪 Walkthrough
`[1,2,3,6,2,3,4,7,8], size=3` → groups [1,2,3],[2,3,4],[6,7,8] → true.

#### 🔁 Variations & Follow-ups
- Same as "Divide Array in Sets of K Consecutive Numbers" (LC 1296).

---

### 5. Merge Triplets to Form Target Triplet
**Difficulty:** Medium · **Asked at:** Amazon · **LeetCode #:** 1899

#### 📋 Problem Statement
You may take element-wise max of chosen triplets. Can you form `target`?

#### 🔍 Pattern Recognition
- "element-wise max to reach target" → greedy: only use triplets that don't exceed target in any position; OR-combine their "hits."

#### ⚡ Optimized Approach — Time O(n), Space O(1)
```javascript
function solveOptimal(triplets, target) {
  let a = false, b = false, c = false;
  for (const [x, y, z] of triplets) {
    if (x <= target[0] && y <= target[1] && z <= target[2]) { // safe to use
      if (x === target[0]) a = true;
      if (y === target[1]) b = true;
      if (z === target[2]) c = true;
    }
  }
  return a && b && c;
}
```

#### 🧪 Walkthrough
target `[2,7,5]`: find safe triplets hitting each coordinate exactly → true if all three covered.

#### 🔁 Variations & Follow-ups
- Discarding any triplet exceeding the target in a position is the key insight.

---

### 6. Partition Labels
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 763

#### 📋 Problem Statement
Partition the string so each letter appears in at most one part; return part sizes.

#### 🔍 Pattern Recognition
- "each letter in one part" → greedy coverage using each letter's **last occurrence**.

#### ⚡ Optimized Approach — Time O(n), Space O(1)
**Key Insight:** extend the current part to the furthest last-occurrence of any letter seen; cut when i reaches that boundary.
```javascript
function solveOptimal(s) {
  const last = {};
  for (let i = 0; i < s.length; i++) last[s[i]] = i;
  const res = [];
  let start = 0, end = 0;
  for (let i = 0; i < s.length; i++) {
    end = Math.max(end, last[s[i]]);     // furthest this part must extend
    if (i === end) { res.push(end - start + 1); start = i + 1; }
  }
  return res;
}
```

#### 🧪 Walkthrough
`"ababcbacadefegdehijhklij"` → `[9,7,8]`.

#### 🔁 Variations & Follow-ups
- Same "expand to furthest boundary" idea as Jump Game II.

---

### 7. Valid Parenthesis String
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 678

#### 📋 Problem Statement
String of `(`, `)`, `*` (wildcard: `(`, `)`, or empty). Is it a valid parenthesization?

#### 🔍 Pattern Recognition
- "validate with wildcards" → greedy: track the **range** `[low, high]` of possible open-paren counts.

#### ⚡ Optimized Approach — Time O(n), Space O(1)
**Key Insight:** `low` = min open assuming `*`=`)`; `high` = max open assuming `*`=`(`. Valid iff `high` never goes negative and `low` ends at 0.
```javascript
function solveOptimal(s) {
  let low = 0, high = 0;
  for (const c of s) {
    if (c === '(') { low++; high++; }
    else if (c === ')') { low--; high--; }
    else { low--; high++; }              // '*' could be ')' or '('
    if (high < 0) return false;          // too many ')'
    if (low < 0) low = 0;                // clamp: '*' won't be a ')' here
  }
  return low === 0;
}
```

#### 🧪 Walkthrough
`"(*))"` → ranges stay valid, low ends 0 → true.

#### 🔁 Variations & Follow-ups
- The "range of open count" trick avoids exponential branching on `*`.

---

### 8. Candy
**Difficulty:** Hard · **Asked at:** Amazon, Microsoft · **LeetCode #:** 135

#### 📋 Problem Statement
Each child has a rating; each gets ≥ 1 candy, and a child with a higher rating than a neighbor gets more. Minimize total candy.

#### 🔍 Pattern Recognition
- "satisfy both neighbors" → **two greedy passes** (left-to-right, then right-to-left), take the max.

#### ⚡ Optimized Approach — Time O(n), Space O(n)
```javascript
function solveOptimal(ratings) {
  const n = ratings.length;
  const candy = new Array(n).fill(1);
  for (let i = 1; i < n; i++)                    // left → right
    if (ratings[i] > ratings[i-1]) candy[i] = candy[i-1] + 1;
  for (let i = n - 2; i >= 0; i--)               // right → left
    if (ratings[i] > ratings[i+1]) candy[i] = Math.max(candy[i], candy[i+1] + 1);
  return candy.reduce((a, b) => a + b, 0);
}
```

#### 🧪 Walkthrough
`[1,0,2]` → left pass `[1,1,2]`, right pass `[2,1,2]` → total **5**.

#### 🔁 Variations & Follow-ups
- One pass each direction satisfies both constraints; the max merges them.

➡️ Next: [03 · Advanced & Extras](./03-advanced-and-extras.md)
