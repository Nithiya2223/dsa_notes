# HashMaps & Sets — Interview Questions

## 📊 Problem Difficulty Map

| # | Problem | Difficulty | Companies | Pattern Used |
|---|---------|------------|-----------|--------------|
| 1 | Two Sum | Easy | Google, Amazon, Meta | Complement lookup |
| 2 | Group Anagrams | Medium | Amazon, Meta, Uber | Canonical-key grouping |
| 3 | Top K Frequent Elements | Medium | Amazon, Meta, Google | Frequency map + bucket sort |
| 4 | Encode and Decode TinyURL | Medium | Amazon, Google | Two maps (bijection) |
| 5 | Design HashMap | Easy | Amazon, Meta | Buckets + chaining |
| 6 | Longest Consecutive Sequence | Medium | Google, Meta, Amazon | HashSet boundary check |
| 7 | Subarray Sum Equals K | Medium | Meta, Amazon, Google | Prefix sum + map |
| 8 | Valid Sudoku | Medium | Amazon, Apple | Sets per row/col/box |
| 9 | Word Pattern | Easy | Amazon, Microsoft | Two-way mapping |
| 10 | First Missing Positive | Hard | Amazon, Google | Index-as-hash / set |

---

## Problems

---

### 1. Two Sum
**Difficulty:** Easy · **Asked at:** Google, Amazon, Meta · **LeetCode #:** 1

#### 📋 Problem Statement
Return indices of two numbers in `nums` that add to `target`. Exactly one answer.

#### 🔍 Pattern Recognition
- "two numbers add to target" + "have I seen the complement?" → **complement lookup in a map**.

#### 🐌 Brute Force
Every pair, O(n²) time, O(1) space.

#### ⚡ Optimized Approach
**Key Insight:** store value→index as you scan; for each `x`, look up `target - x` in O(1).
**Complexity:** Time O(n), Space O(n).
```javascript
function solveOptimal(nums, target) {
  const seen = new Map();
  for (let i = 0; i < nums.length; i++) {
    const need = target - nums[i];
    if (seen.has(need)) return [seen.get(need), i];
    seen.set(nums[i], i);
  }
  return [];
}
```

#### 🧪 Walkthrough
`[3,2,4], t=6`: store 3→0; 2 need 4 (no), store 2→1; 4 need 2 (yes) → `[1,2]`.

#### 🔁 Variations & Follow-ups
- Sorted input → two pointers, O(1) space. All pairs → don't return early.

---

### 2. Group Anagrams
**Difficulty:** Medium · **Asked at:** Amazon, Meta, Uber · **LeetCode #:** 49

#### 📋 Problem Statement
Group words that are anagrams of each other.

#### 🔍 Pattern Recognition
- "group by rearrangement" → map keyed by a **canonical form** all anagrams share.

#### ⚡ Optimized Approach
**Key Insight:** use a 26-length count signature as the key → O(k) per word (no sort).
**Complexity:** Time O(n·k), Space O(n·k).
```javascript
function solveOptimal(strs) {
  const groups = new Map();
  for (const s of strs) {
    const count = new Array(26).fill(0);
    for (const ch of s) count[ch.charCodeAt(0) - 97]++;
    const key = count.join('#');          // e.g. "1#0#0#...#1"
    if (!groups.has(key)) groups.set(key, []);
    groups.get(key).push(s);
  }
  return [...groups.values()];
}
```

#### 🧪 Walkthrough
"eat"/"tea"/"ate" share signature → one group; "tan"/"nat" another; "bat" alone.

#### 🔁 Variations & Follow-ups
- Sorted-string key is simpler (O(k log k)); count signature is faster for long words.

---

### 3. Top K Frequent Elements
**Difficulty:** Medium · **Asked at:** Amazon, Meta, Google · **LeetCode #:** 347

#### 📋 Problem Statement
Return the `k` most frequent elements.

#### 🔍 Pattern Recognition
- "k most frequent" → **frequency map** + selection (heap O(n log k) or bucket sort O(n)).

#### 🐌 Brute Force
Count, sort by frequency O(n log n), take k.

#### ⚡ Optimized Approach (bucket sort, O(n))
**Key Insight:** a value's frequency is between 1 and n, so bucket by frequency and read from the high end.
**Complexity:** Time O(n), Space O(n).
```javascript
function solveOptimal(nums, k) {
  const freq = new Map();
  for (const x of nums) freq.set(x, (freq.get(x) || 0) + 1);
  const buckets = Array.from({ length: nums.length + 1 }, () => []); // index = frequency
  for (const [val, f] of freq) buckets[f].push(val);
  const res = [];
  for (let f = buckets.length - 1; f >= 0 && res.length < k; f--) {
    for (const val of buckets[f]) {
      res.push(val);
      if (res.length === k) return res;
    }
  }
  return res;
}
```

#### 🧪 Walkthrough
`[1,1,1,2,2,3], k=2`: freq {1:3,2:2,3:1} → buckets[3]=[1], buckets[2]=[2] → `[1,2]`.

#### 🔁 Variations & Follow-ups
- **Top K Frequent Words** (LC 692): tie-break alphabetically → heap with custom comparator.

---

### 4. Encode and Decode TinyURL
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 535

#### 📋 Problem Statement
Design `encode(longUrl)` → short URL and `decode(shortUrl)` → original.

#### 🔍 Pattern Recognition
- "stable bijection between two values" → **two hashmaps** (or one + a counter/random id).

#### ⚡ Optimized Approach
**Complexity:** O(1) average per op, O(n) space.
```javascript
class Codec {
  constructor() { this.map = new Map(); this.counter = 0; }
  encode(longUrl) {
    const key = (this.counter++).toString(36); // base-36 id
    this.map.set(key, longUrl);
    return "http://tinyurl.com/" + key;
  }
  decode(shortUrl) {
    const key = shortUrl.split('/').pop();
    return this.map.get(key);
  }
}
```

#### 🧪 Walkthrough
encode("https://leetcode.com") → ".../0"; decode(".../0") → original.

#### 🔁 Variations & Follow-ups
- Use random ids + collision check for unguessable URLs.

---

### 5. Design HashMap
**Difficulty:** Easy · **Asked at:** Amazon, Meta · **LeetCode #:** 706

#### 📋 Problem Statement
Implement `put`, `get`, `remove` without using built-in hash tables.

#### 🔍 Pattern Recognition
- "design a hashmap" → **bucket array + chaining**, hash via modulo.

#### ⚡ Optimized Approach
**Complexity:** O(1) average per op, O(n) space.
```javascript
class MyHashMap {
  constructor() { this.size = 1009; this.buckets = Array.from({length:this.size},()=>[]); }
  _h(key) { return key % this.size; }
  put(key, value) {
    const b = this.buckets[this._h(key)];
    const pair = b.find(p => p[0] === key);
    if (pair) pair[1] = value; else b.push([key, value]);
  }
  get(key) {
    const pair = this.buckets[this._h(key)].find(p => p[0] === key);
    return pair ? pair[1] : -1;
  }
  remove(key) {
    const b = this.buckets[this._h(key)];
    const i = b.findIndex(p => p[0] === key);
    if (i !== -1) b.splice(i, 1);
  }
}
```

#### 🧪 Walkthrough
put(1,1); get(1)→1; remove(1); get(1)→-1.

#### 🔁 Variations & Follow-ups
- Use a prime bucket count (1009) to spread hashes; resize on high load for true O(1).

---

### 6. Longest Consecutive Sequence
**Difficulty:** Medium · **Asked at:** Google, Meta, Amazon · **LeetCode #:** 128

#### 📋 Problem Statement
Length of the longest run of consecutive integers (any order), in O(n).

#### 🔍 Pattern Recognition
- "consecutive integers" + "O(n)" → **HashSet**; only start counting at sequence beginnings.

#### 🐌 Brute Force
Sort then scan → O(n log n) (violates the O(n) ask).

#### ⚡ Optimized Approach
**Key Insight:** put all in a set; a number `x` starts a sequence only if `x-1` is absent. Count up from each start.
**Complexity:** Time O(n), Space O(n).
```javascript
function solveOptimal(nums) {
  const set = new Set(nums);
  let best = 0;
  for (const x of set) {
    if (set.has(x - 1)) continue;     // not a start → skip
    let len = 1, cur = x;
    while (set.has(cur + 1)) { cur++; len++; }
    best = Math.max(best, len);
  }
  return best;
}
```
Each number is visited at most twice (once as a candidate, once while extending), so it's O(n).

#### 🧪 Walkthrough
`[100,4,200,1,3,2]`: start 1 → 1,2,3,4 → length **4**.

#### 🔁 Variations & Follow-ups
- **Return the actual sequence?** Track the start when you find a longer run.

---

### 7. Subarray Sum Equals K
**Difficulty:** Medium · **Asked at:** Meta, Amazon, Google · **LeetCode #:** 560

#### 📋 Problem Statement
Count contiguous subarrays whose sum equals `k` (values may be negative).

#### 🔍 Pattern Recognition
- "contiguous subarray sum = k" with negatives → **prefix sum + hashmap** (sliding window fails with negatives).

#### 🐌 Brute Force
All subarrays, O(n²).

#### ⚡ Optimized Approach
**Key Insight:** if `prefix[j] - prefix[i] = k`, then a subarray sums to k. So for each running prefix, count how many earlier prefixes equal `prefix - k`.
**Complexity:** Time O(n), Space O(n).
```javascript
function solveOptimal(nums, k) {
  const count = new Map([[0, 1]]); // prefix sum 0 seen once (empty prefix)
  let prefix = 0, ans = 0;
  for (const x of nums) {
    prefix += x;
    ans += count.get(prefix - k) || 0; // earlier prefixes that make sum k
    count.set(prefix, (count.get(prefix) || 0) + 1);
  }
  return ans;
}
```

#### 🧪 Walkthrough
`[1,1,1], k=2`: prefixes 1,2,3; at 2 found prefix-k=0 (1×); at 3 found 1 (1×) → **2**.

#### 🔁 Variations & Follow-ups
- **Longest such subarray?** Store the first index of each prefix sum (folder 07).

---

### 8. Valid Sudoku
**Difficulty:** Medium · **Asked at:** Amazon, Apple · **LeetCode #:** 36

#### 📋 Problem Statement
Determine if a partially filled 9×9 board is valid (no dup in any row, column, or 3×3 box).

#### 🔍 Pattern Recognition
- "no duplicates within groups" → a **set per row, per column, per box**.

#### ⚡ Optimized Approach
**Key Insight:** one pass; encode the box by `floor(r/3)*3 + floor(c/3)`.
**Complexity:** Time O(1) (fixed 81 cells), Space O(1).
```javascript
function solveOptimal(board) {
  const rows = Array.from({length:9},()=>new Set());
  const cols = Array.from({length:9},()=>new Set());
  const boxes = Array.from({length:9},()=>new Set());
  for (let r = 0; r < 9; r++) {
    for (let c = 0; c < 9; c++) {
      const v = board[r][c];
      if (v === '.') continue;
      const b = Math.floor(r/3)*3 + Math.floor(c/3);
      if (rows[r].has(v) || cols[c].has(v) || boxes[b].has(v)) return false;
      rows[r].add(v); cols[c].add(v); boxes[b].add(v);
    }
  }
  return true;
}
```

#### 🧪 Walkthrough
Any repeat in a row/col/box returns false immediately; otherwise true.

#### 🔁 Variations & Follow-ups
- **Solve the Sudoku** → backtracking (folder 11).

---

### 9. Word Pattern
**Difficulty:** Easy · **Asked at:** Amazon, Microsoft · **LeetCode #:** 290

#### 📋 Problem Statement
Given `pattern` and `s`, decide if words in `s` follow the same one-to-one letter pattern.

#### 🔍 Pattern Recognition
- "bijection between two sequences" → **two maps** (char→word and word→char) to enforce 1:1.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(n).
```javascript
function solveOptimal(pattern, s) {
  const words = s.split(' ');
  if (words.length !== pattern.length) return false;
  const c2w = new Map(), w2c = new Map();
  for (let i = 0; i < pattern.length; i++) {
    const c = pattern[i], w = words[i];
    if (c2w.has(c) && c2w.get(c) !== w) return false;
    if (w2c.has(w) && w2c.get(w) !== c) return false;
    c2w.set(c, w); w2c.set(w, c);
  }
  return true;
}
```

#### 🧪 Walkthrough
`"abba", "dog cat cat dog"` → a↔dog, b↔cat, consistent → true. `"abba","dog cat cat fish"` → false.

#### 🔁 Variations & Follow-ups
- **Isomorphic Strings** (LC 205): same idea on characters.

---

### 10. First Missing Positive
**Difficulty:** Hard · **Asked at:** Amazon, Google · **LeetCode #:** 41

#### 📋 Problem Statement
Find the smallest missing **positive** integer in O(n) time and O(1) extra space.

#### 🔍 Pattern Recognition
- "smallest missing positive, O(1) space" → use the **array itself as a hashset** (index-as-hash).
- With a set it's trivial O(n)/O(n); the O(1)-space twist is the index trick.

#### 🐌 Brute Force / Set version
Put positives in a set, then probe 1,2,3,… → O(n) time, O(n) space.
```javascript
function solveSet(nums) {
  const set = new Set(nums);
  let i = 1;
  while (set.has(i)) i++;
  return i;
}
```

#### ⚡ Optimized Approach (O(1) space, cyclic placement)
**Key Insight:** the answer is in `[1, n+1]`. Place each value `v` (if `1≤v≤n`) at index `v-1`; the first index not holding its proper value reveals the answer.
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(nums) {
  const n = nums.length;
  for (let i = 0; i < n; i++) {
    while (nums[i] >= 1 && nums[i] <= n && nums[nums[i] - 1] !== nums[i]) {
      const j = nums[i] - 1;                  // home index for this value
      [nums[i], nums[j]] = [nums[j], nums[i]]; // swap to its home
    }
  }
  for (let i = 0; i < n; i++) if (nums[i] !== i + 1) return i + 1;
  return n + 1;
}
```

#### 🧪 Walkthrough
`[3,4,-1,1]` → after placement `[1,-1,3,4]` → index 1 should hold 2 but doesn't → answer **2**.

#### 🔁 Variations & Follow-ups
- If O(n) space is allowed, the set version is far simpler — state both and let the interviewer choose.

➡️ Next: [03 · Advanced & Extras](./03-advanced-and-extras.md)
