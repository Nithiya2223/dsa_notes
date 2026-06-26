# Sliding Window — Interview Questions

## 📊 Problem Difficulty Map

| # | Problem | Difficulty | Companies | Pattern Used |
|---|---------|------------|-----------|--------------|
| 1 | Longest Substring Without Repeating Characters | Medium | Amazon, Google, Meta | Variable window + last-seen map |
| 2 | Minimum Window Substring | Hard | Meta, Amazon, Uber | Variable window + need/have counts |
| 3 | Sliding Window Maximum | Hard | Amazon, Google | Fixed window + monotonic deque |
| 4 | Permutation in String | Medium | Microsoft, Amazon | Fixed window + freq match |
| 5 | Fruit Into Baskets | Medium | Amazon, Google | At-most-2-distinct window |
| 6 | Maximum Average Subarray I | Easy | Meta, Google | Fixed window sum |
| 7 | Longest Repeating Character Replacement | Medium | Amazon, Google | Window + max-freq |
| 8 | Minimum Size Subarray Sum | Medium | Amazon, Meta | Shortest valid window |
| 9 | Find All Anagrams in a String | Medium | Amazon, Meta | Fixed window + freq match |
| 10 | Substring with Concatenation of All Words | Hard | Amazon | Fixed window of word-blocks |

---

## Problems

---

### 1. Longest Substring Without Repeating Characters
**Difficulty:** Medium · **Asked at:** Amazon, Google, Meta · **LeetCode #:** 3

#### 📋 Problem Statement
Length of the longest substring with all unique characters.

#### 🔍 Pattern Recognition
- "longest substring with property" → **variable window**; track last index of each char to jump `left`.

#### 🐌 Brute Force
Check every substring's uniqueness → O(n²)/O(n³).

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(min(n, charset)).
```javascript
function solveOptimal(s) {
  const last = new Map();
  let left = 0, best = 0;
  for (let right = 0; right < s.length; right++) {
    const c = s[right];
    if (last.has(c) && last.get(c) >= left) left = last.get(c) + 1; // jump past prev occurrence
    last.set(c, right);
    best = Math.max(best, right - left + 1);
  }
  return best;
}
```

#### 🧪 Walkthrough
`"abcabcbb"`: window "abc" (3); at 2nd 'a' left→1; max stays **3**.

#### 🔁 Variations & Follow-ups
- At most k distinct (LC 340) / exactly k distinct (= atMost(k) − atMost(k−1)).

---

### 2. Minimum Window Substring
**Difficulty:** Hard · **Asked at:** Meta, Amazon, Uber · **LeetCode #:** 76

#### 📋 Problem Statement
Smallest substring of `s` containing all chars of `t` (with multiplicity).

#### 🔍 Pattern Recognition
- "smallest window containing all of X" → variable window + `need`/`window` counts + `have` matched counter.

#### ⚡ Optimized Approach
**Complexity:** Time O(n+m), Space O(charset).
```javascript
function solveOptimal(s, t) {
  if (!t.length) return "";
  const need = new Map();
  for (const c of t) need.set(c, (need.get(c) || 0) + 1);
  let have = 0, required = need.size, left = 0;
  let best = [Infinity, 0, 0];
  const win = new Map();
  for (let right = 0; right < s.length; right++) {
    const c = s[right];
    win.set(c, (win.get(c) || 0) + 1);
    if (need.has(c) && win.get(c) === need.get(c)) have++;
    while (have === required) {
      if (right - left + 1 < best[0]) best = [right - left + 1, left, right];
      const lc = s[left];
      win.set(lc, win.get(lc) - 1);
      if (need.has(lc) && win.get(lc) < need.get(lc)) have--;
      left++;
    }
  }
  return best[0] === Infinity ? "" : s.slice(best[1], best[2] + 1);
}
```

#### 🧪 Walkthrough
`s="ADOBECODEBANC", t="ABC"` → `"BANC"`.

#### 🔁 Variations & Follow-ups
- Minimum window containing all distinct chars of `s` itself.

---

### 3. Sliding Window Maximum
**Difficulty:** Hard · **Asked at:** Amazon, Google · **LeetCode #:** 239

#### 📋 Problem Statement
For each window of size `k`, return the maximum.

#### 🔍 Pattern Recognition
- "max in each window" → **monotonic deque** of indices (decreasing values); front = current max.

#### 🐌 Brute Force
Max of each window → O(n·k).

#### ⚡ Optimized Approach
**Key Insight:** keep a deque of indices whose values are decreasing; pop smaller values from the back, pop out-of-window from the front.
**Complexity:** Time O(n), Space O(k).
```javascript
function solveOptimal(nums, k) {
  const dq = [];          // stores indices; nums[dq] is decreasing
  const res = [];
  for (let i = 0; i < nums.length; i++) {
    while (dq.length && dq[0] <= i - k) dq.shift();          // drop out-of-window
    while (dq.length && nums[dq[dq.length - 1]] < nums[i]) dq.pop(); // drop smaller
    dq.push(i);
    if (i >= k - 1) res.push(nums[dq[0]]);                   // front is the max
  }
  return res;
}
```

#### 🧪 Walkthrough
`[1,3,-1,-3,5,3,6,7], k=3` → `[3,3,5,5,6,7]`.

#### 🔁 Variations & Follow-ups
- Sliding window minimum (flip the comparison). Full deque treatment in folder 24.

---

### 4. Permutation in String
**Difficulty:** Medium · **Asked at:** Microsoft, Amazon · **LeetCode #:** 567

#### 📋 Problem Statement
Does `s2` contain a permutation of `s1` as a substring?

#### 🔍 Pattern Recognition
- "permutation/anagram present" → **fixed window of size |s1|** + frequency match.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(1) (26).
```javascript
function solveOptimal(s1, s2) {
  if (s1.length > s2.length) return false;
  const need = new Array(26).fill(0), win = new Array(26).fill(0);
  for (let i = 0; i < s1.length; i++) {
    need[s1.charCodeAt(i) - 97]++;
    win[s2.charCodeAt(i) - 97]++;
  }
  const match = () => need.every((v, i) => v === win[i]);
  if (match()) return true;
  for (let i = s1.length; i < s2.length; i++) {
    win[s2.charCodeAt(i) - 97]++;                 // add new
    win[s2.charCodeAt(i - s1.length) - 97]--;     // drop oldest
    if (match()) return true;
  }
  return false;
}
```

#### 🧪 Walkthrough
`s1="ab", s2="eidbaooo"` → window "ba" matches → true.

#### 🔁 Variations & Follow-ups
- Track a `matches` counter (0..26) to make `match()` O(1) instead of O(26).

---

### 5. Fruit Into Baskets
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 904

#### 📋 Problem Statement
Longest subarray containing at most **2 distinct** values.

#### 🔍 Pattern Recognition
- "longest with at most 2 types" → variable window with `map.size <= 2`.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(fruits) {
  const count = new Map();
  let left = 0, best = 0;
  for (let right = 0; right < fruits.length; right++) {
    count.set(fruits[right], (count.get(fruits[right]) || 0) + 1);
    while (count.size > 2) {
      const lf = fruits[left];
      count.set(lf, count.get(lf) - 1);
      if (count.get(lf) === 0) count.delete(lf);
      left++;
    }
    best = Math.max(best, right - left + 1);
  }
  return best;
}
```

#### 🧪 Walkthrough
`[1,2,1,2,3]` → longest window `[1,2,1,2]` length **4**.

#### 🔁 Variations & Follow-ups
- Generalizes to "at most k distinct" by changing the threshold.

---

### 6. Maximum Average Subarray I
**Difficulty:** Easy · **Asked at:** Meta, Google · **LeetCode #:** 643

#### 📋 Problem Statement
Maximum average of any contiguous subarray of length `k`.

#### 🔍 Pattern Recognition
- "subarray of size k, best average" → **fixed window sum**.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(nums, k) {
  let sum = 0;
  for (let i = 0; i < k; i++) sum += nums[i];
  let best = sum;
  for (let i = k; i < nums.length; i++) {
    sum += nums[i] - nums[i - k];     // add new, drop oldest
    best = Math.max(best, sum);
  }
  return best / k;
}
```

#### 🧪 Walkthrough
`[1,12,-5,-6,50,3], k=4` → best sum 51 (`[12,-5,-6,50]`) → 12.75.

#### 🔁 Variations & Follow-ups
- Maximum sum of size k is the same minus the division.

---

### 7. Longest Repeating Character Replacement
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 424

#### 📋 Problem Statement
You may replace at most `k` characters. Longest substring of one repeating letter achievable?

#### 🔍 Pattern Recognition
- "longest window where (window size − count of most frequent char) ≤ k" → variable window + max-freq.

#### ⚡ Optimized Approach
**Key Insight:** a window is valid if the chars to replace `= len − maxFreq ≤ k`.
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(s, k) {
  const count = new Array(26).fill(0);
  let left = 0, maxFreq = 0, best = 0;
  for (let right = 0; right < s.length; right++) {
    const idx = s.charCodeAt(right) - 65;
    count[idx]++;
    maxFreq = Math.max(maxFreq, count[idx]);
    while (right - left + 1 - maxFreq > k) {      // too many replacements needed
      count[s.charCodeAt(left) - 65]--;
      left++;
    }
    best = Math.max(best, right - left + 1);
  }
  return best;
}
```

#### 🧪 Walkthrough
`s="AABABBA", k=1` → best window length **4** (e.g., "AABA"→"AAAA").

#### 🔁 Variations & Follow-ups
- `maxFreq` is intentionally not decreased on shrink — it only gates window growth, which is fine for the max.

---

### 8. Minimum Size Subarray Sum
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 209

#### 📋 Problem Statement
Smallest length of a contiguous subarray with sum ≥ `target` (positive ints); 0 if none.

#### 🔍 Pattern Recognition
- "shortest subarray with sum ≥ target" (positives) → **shortest-valid variable window**.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(target, nums) {
  let left = 0, sum = 0, best = Infinity;
  for (let right = 0; right < nums.length; right++) {
    sum += nums[right];
    while (sum >= target) {                       // valid → record & shrink
      best = Math.min(best, right - left + 1);
      sum -= nums[left++];
    }
  }
  return best === Infinity ? 0 : best;
}
```

#### 🧪 Walkthrough
`target=7, [2,3,1,2,4,3]` → `[4,3]` length **2**.

#### 🔁 Variations & Follow-ups
- With negatives → prefix sums + monotonic deque (LC 862, harder).

---

### 9. Find All Anagrams in a String
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 438

#### 📋 Problem Statement
Return start indices of all substrings of `s` that are anagrams of `p`.

#### 🔍 Pattern Recognition
- "all anagram occurrences" → **fixed window of size |p|** + frequency match (like Permutation in String, collecting all).

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(s, p) {
  const res = [];
  if (s.length < p.length) return res;
  const need = new Array(26).fill(0), win = new Array(26).fill(0);
  for (const c of p) need[c.charCodeAt(0) - 97]++;
  for (let i = 0; i < s.length; i++) {
    win[s.charCodeAt(i) - 97]++;                  // add new
    if (i >= p.length) win[s.charCodeAt(i - p.length) - 97]--; // drop oldest
    if (i >= p.length - 1 && need.every((v, k) => v === win[k])) res.push(i - p.length + 1);
  }
  return res;
}
```

#### 🧪 Walkthrough
`s="cbaebabacd", p="abc"` → indices `[0, 6]`.

#### 🔁 Variations & Follow-ups
- Maintain a match counter for O(1) comparison instead of O(26).

---

### 10. Substring with Concatenation of All Words
**Difficulty:** Hard · **Asked at:** Amazon · **LeetCode #:** 30

#### 📋 Problem Statement
All start indices where a substring is a concatenation of every word in `words` (each once, any order, equal-length words).

#### 🔍 Pattern Recognition
- "concatenation of fixed-length blocks" → sliding window over **word-sized blocks**, with `wordLen` offsets.

#### ⚡ Optimized Approach
**Key Insight:** since all words are length `L`, slide in steps and compare a frequency map of words within each window of `numWords·L`.
**Complexity:** Time O(n · L), Space O(words).
```javascript
function solveOptimal(s, words) {
  const res = [];
  if (!words.length) return res;
  const L = words[0].length, num = words.length, total = L * num;
  if (s.length < total) return res;
  const need = new Map();
  for (const w of words) need.set(w, (need.get(w) || 0) + 1);
  for (let offset = 0; offset < L; offset++) {        // L possible alignments
    let left = offset, count = 0;
    const win = new Map();
    for (let r = offset; r + L <= s.length; r += L) {
      const word = s.substr(r, L);
      if (need.has(word)) {
        win.set(word, (win.get(word) || 0) + 1);
        count++;
        while (win.get(word) > need.get(word)) {      // too many of this word → shrink
          const lw = s.substr(left, L);
          win.set(lw, win.get(lw) - 1);
          left += L; count--;
        }
        if (count === num) { res.push(left); }        // full match
      } else {                                         // invalid word → reset window
        win.clear(); count = 0; left = r + L;
      }
    }
  }
  return res;
}
```

#### 🧪 Walkthrough
`s="barfoothefoobarman", words=["foo","bar"]` → `[0, 9]`.

#### 🔁 Variations & Follow-ups
- If words can repeat, the frequency map handles multiplicity correctly.

➡️ Next: [03 · Advanced & Extras](./03-advanced-and-extras.md)
