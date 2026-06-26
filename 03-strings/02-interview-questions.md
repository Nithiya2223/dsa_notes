# Strings — Interview Questions

## 📊 Problem Difficulty Map

| # | Problem | Difficulty | Companies | Pattern Used |
|---|---------|------------|-----------|--------------|
| 1 | Valid Anagram | Easy | Amazon, Meta | Frequency count |
| 2 | Valid Palindrome | Easy | Meta, Amazon | Two pointers |
| 3 | Longest Common Prefix | Easy | Amazon, Adobe | Vertical scan |
| 4 | Reverse Words in a String | Medium | Amazon, Microsoft | Split/trim/reverse |
| 5 | String to Integer (atoi) | Medium | Amazon, Microsoft | Parsing state machine |
| 6 | Longest Substring Without Repeating Characters | Medium | Amazon, Google, Meta | Sliding window |
| 7 | Group Anagrams | Medium | Amazon, Meta, Uber | HashMap canonical key |
| 8 | Encode and Decode Strings | Medium | Google, Meta | Length-prefix encoding |
| 9 | Longest Palindromic Substring | Medium | Amazon, Microsoft | Expand around center |
| 10 | Minimum Window Substring (intro) | Hard | Meta, Amazon, Uber | Sliding window + counts |
| 11 | Roman to Integer | Easy | Amazon, Microsoft | Linear scan |
| 12 | Count and Say | Medium | Amazon, Meta | Run-length scan |

---

## Problems

---

### 1. Valid Anagram
**Difficulty:** Easy · **Asked at:** Amazon, Meta · **LeetCode #:** 242

#### 📋 Problem Statement
Return `true` if `t` is an anagram of `s` (same characters, same counts).

#### 🔍 Pattern Recognition
- "same characters rearranged" → **frequency counting**. Equal length is a quick prerequisite.

#### 🐌 Brute Force Approach
Sort both and compare. Time O(n log n), Space O(n). Simple but not optimal.
```javascript
function solveBrute(s, t) {
  return [...s].sort().join('') === [...t].sort().join('');
}
```

#### ⚡ Optimized Approach
**Key Insight:** count each char up for `s`, down for `t`; all zero → anagram.
**Complexity:** Time O(n), Space O(1) (26 letters).
```javascript
function solveOptimal(s, t) {
  if (s.length !== t.length) return false;
  const freq = new Array(26).fill(0);
  for (let i = 0; i < s.length; i++) {
    freq[s.charCodeAt(i) - 97]++;
    freq[t.charCodeAt(i) - 97]--;
  }
  return freq.every(c => c === 0);
}
```

#### 🧪 Walkthrough
`s="anagram", t="nagaram"`: counts cancel to all 0 → `true`.

#### 🔁 Variations & Follow-ups
- **Unicode input?** Use a `Map` instead of a 26-array.
- **Group anagrams?** Problem 7.

---

### 2. Valid Palindrome
**Difficulty:** Easy · **Asked at:** Meta, Amazon · **LeetCode #:** 125

#### 📋 Problem Statement
Considering only alphanumeric characters and ignoring case, is `s` a palindrome?

#### 🔍 Pattern Recognition
- "reads same both ways" → **two pointers** from both ends, skipping non-alphanumerics.

#### 🐌 Brute Force Approach
Clean the string, reverse it, compare. O(n) time, O(n) space.

#### ⚡ Optimized Approach
**Key Insight:** two pointers compare ends inward, skipping junk → O(1) extra space.
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(s) {
  const isAlnum = c => /[a-z0-9]/i.test(c);
  let l = 0, r = s.length - 1;
  while (l < r) {
    while (l < r && !isAlnum(s[l])) l++;        // skip non-alphanumeric
    while (l < r && !isAlnum(s[r])) r--;
    if (s[l].toLowerCase() !== s[r].toLowerCase()) return false;
    l++; r--;
  }
  return true;
}
```

#### 🧪 Walkthrough
`"A man, a plan, a canal: Panama"` → ignoring junk/case, mirror matches → `true`.

#### 🔁 Variations & Follow-ups
- **Allow one deletion?** Valid Palindrome II — on mismatch, try skipping left or right (LC 680).

---

### 3. Longest Common Prefix
**Difficulty:** Easy · **Asked at:** Amazon, Adobe · **LeetCode #:** 14

#### 📋 Problem Statement
Find the longest common prefix string among an array of strings; `""` if none.

#### 🔍 Pattern Recognition
- "common prefix across many strings" → compare column by column (vertical scan).

#### ⚡ Optimized Approach
**Key Insight:** the answer can't be longer than the shortest string; scan character columns until a mismatch.
**Complexity:** Time O(S) where S = total characters, Space O(1).
```javascript
function solveOptimal(strs) {
  if (!strs.length) return "";
  for (let i = 0; i < strs[0].length; i++) {
    const c = strs[0][i];
    for (let j = 1; j < strs.length; j++) {
      if (i >= strs[j].length || strs[j][i] !== c) return strs[0].slice(0, i);
    }
  }
  return strs[0];
}
```

#### 🧪 Walkthrough
`["flower","flow","flight"]`: col 0 'f', col 1 'l', col 2 'o' vs 'i' mismatch → `"fl"`.

#### 🔁 Variations & Follow-ups
- **Trie approach** scales for many prefix queries (folder 17).

---

### 4. Reverse Words in a String
**Difficulty:** Medium · **Asked at:** Amazon, Microsoft · **LeetCode #:** 151

#### 📋 Problem Statement
Reverse the order of words; collapse multiple spaces; trim ends.

#### 🔍 Pattern Recognition
- "reverse word order" → split on whitespace, filter empties, reverse, join.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(n).
```javascript
function solveOptimal(s) {
  return s.trim().split(/\s+/).reverse().join(' '); // \s+ collapses runs of spaces
}
```
**O(1)-space follow-up (char array):** reverse the entire array, then reverse each word — the same triple-reversal trick as Rotate Array.

#### 🧪 Walkthrough
`"  the sky  is blue "` → trim → `["the","sky","is","blue"]` → reverse → `"blue is sky the"`.

#### 🔁 Variations & Follow-ups
- **Reverse characters of each word but keep order?** (LC 557) — map over words.

---

### 5. String to Integer (atoi)
**Difficulty:** Medium · **Asked at:** Amazon, Microsoft · **LeetCode #:** 8

#### 📋 Problem Statement
Parse a leading integer: skip leading spaces, optional sign, digits until a non-digit; clamp to 32-bit range `[-2³¹, 2³¹−1]`.

#### 🔍 Pattern Recognition
- "parse with rules" → **state-machine linear scan**; handle each phase explicitly.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(s) {
  const INT_MAX = 2147483647, INT_MIN = -2147483648;
  let i = 0, n = s.length;
  while (i < n && s[i] === ' ') i++;            // 1) skip spaces
  let sign = 1;
  if (s[i] === '+' || s[i] === '-') { sign = s[i] === '-' ? -1 : 1; i++; } // 2) sign
  let num = 0;
  while (i < n && s[i] >= '0' && s[i] <= '9') { // 3) digits
    num = num * 10 + (s.charCodeAt(i) - 48);
    if (sign === 1 && num > INT_MAX) return INT_MAX;   // 4) clamp
    if (sign === -1 && -num < INT_MIN) return INT_MIN;
    i++;
  }
  return sign * num;
}
```

#### 🧪 Walkthrough
`"   -042"` → skip spaces → sign −1 → digits 042 → −42.

#### 🔁 Variations & Follow-ups
- Watch overflow: clamp *during* accumulation, not after.

---

### 6. Longest Substring Without Repeating Characters
**Difficulty:** Medium · **Asked at:** Amazon, Google, Meta · **LeetCode #:** 3

#### 📋 Problem Statement
Length of the longest substring with all distinct characters.

#### 🔍 Pattern Recognition
- "longest substring with a property" → **sliding window** + a set/map of last-seen positions.

#### 🐌 Brute Force Approach
Check every substring for uniqueness → O(n²) or O(n³).

#### ⚡ Optimized Approach
**Key Insight:** expand the right edge; when a repeat appears, jump the left edge past the previous occurrence.
**Complexity:** Time O(n), Space O(min(n, charset)).
```javascript
function solveOptimal(s) {
  const last = new Map();           // char -> last index seen
  let left = 0, best = 0;
  for (let right = 0; right < s.length; right++) {
    const c = s[right];
    if (last.has(c) && last.get(c) >= left) left = last.get(c) + 1; // shrink window
    last.set(c, right);
    best = Math.max(best, right - left + 1);
  }
  return best;
}
```

#### 🧪 Walkthrough
`"abcabcbb"`: window grows "abc" (3); at second 'a' left jumps to 1; max stays **3**.

#### 🔁 Variations & Follow-ups
- **At most k distinct chars?** (LC 340) generalize the window. Full treatment in folder 06.

---

### 7. Group Anagrams
**Difficulty:** Medium · **Asked at:** Amazon, Meta, Uber · **LeetCode #:** 49

#### 📋 Problem Statement
Group strings that are anagrams of each other.

#### 🔍 Pattern Recognition
- "group by being rearrangements" → **hashmap keyed by a canonical form** all anagrams share.

#### ⚡ Optimized Approach
**Key Insight:** sorted characters (or a count signature) are identical for anagrams → use as the map key.
**Complexity:** Time O(n·k log k) (sorted key) or O(n·k) (count key); Space O(n·k).
```javascript
function solveOptimal(strs) {
  const groups = new Map();
  for (const s of strs) {
    const key = [...s].sort().join('');   // canonical key
    if (!groups.has(key)) groups.set(key, []);
    groups.get(key).push(s);
  }
  return [...groups.values()];
}
```

#### 🧪 Walkthrough
`["eat","tea","tan","ate","nat","bat"]` → keys: "aet"→[eat,tea,ate], "ant"→[tan,nat], "abt"→[bat].

#### 🔁 Variations & Follow-ups
- **O(k) key** (no sort): build `count[26]` and join into a string like `"1#0#1#..."`.

---

### 8. Encode and Decode Strings
**Difficulty:** Medium · **Asked at:** Google, Meta · **LeetCode #:** 271

#### 📋 Problem Statement
Design `encode(list) -> string` and `decode(string) -> list` that survive any characters (including delimiters).

#### 🔍 Pattern Recognition
- "serialize with arbitrary content" → **length-prefix encoding** (can't rely on a delimiter char).

#### ⚡ Optimized Approach
**Key Insight:** prefix each string with its length and a separator, e.g. `"5#hello"`. Decoding reads the length, then exactly that many chars.
**Complexity:** Time O(n), Space O(n).
```javascript
function encode(strs) {
  return strs.map(s => s.length + '#' + s).join('');
}
function decode(s) {
  const res = [];
  let i = 0;
  while (i < s.length) {
    let j = i;
    while (s[j] !== '#') j++;             // read the length digits
    const len = parseInt(s.slice(i, j), 10);
    const str = s.slice(j + 1, j + 1 + len);
    res.push(str);
    i = j + 1 + len;                       // jump past this chunk
  }
  return res;
}
```

#### 🧪 Walkthrough
`["lo#ve","you"]` → encode `"5#lo#ve3#you"` → decode reads len 5 → "lo#ve", len 3 → "you".

#### 🔁 Variations & Follow-ups
- The embedded `#` inside data is safe because we use the **length**, not the delimiter, to split.

---

### 9. Longest Palindromic Substring
**Difficulty:** Medium · **Asked at:** Amazon, Microsoft · **LeetCode #:** 5

#### 📋 Problem Statement
Return the longest substring of `s` that is a palindrome.

#### 🔍 Pattern Recognition
- "longest palindrome" → **expand around center** (each of 2n−1 centers).

#### 🐌 Brute Force Approach
Check all substrings for palindrome-ness → O(n³).

#### ⚡ Optimized Approach
**Key Insight:** every palindrome has a center (a char or a gap). Expand outward from each center.
**Complexity:** Time O(n²), Space O(1).
```javascript
function solveOptimal(s) {
  let start = 0, maxLen = 0;
  const expand = (l, r) => {
    while (l >= 0 && r < s.length && s[l] === s[r]) { l--; r++; }
    if (r - l - 1 > maxLen) { maxLen = r - l - 1; start = l + 1; }
  };
  for (let i = 0; i < s.length; i++) {
    expand(i, i);      // odd-length center
    expand(i, i + 1);  // even-length center
  }
  return s.slice(start, start + maxLen);
}
```

#### 🧪 Walkthrough
`"babad"`: center 'a'(idx1) expands to "bab" (len 3). Answer `"bab"` (or "aba").

#### 🔁 Variations & Follow-ups
- **Count palindromic substrings** (LC 647): sum expansions instead of taking the max.
- **O(n) Manacher's** exists but is rarely required.

---

### 10. Minimum Window Substring (intro)
**Difficulty:** Hard · **Asked at:** Meta, Amazon, Uber · **LeetCode #:** 76

#### 📋 Problem Statement
Smallest substring of `s` containing all characters of `t` (with multiplicity); `""` if none.

#### 🔍 Pattern Recognition
- "smallest substring containing all of X" → **variable sliding window** with a need-count map and a `have/need` matched counter.

#### ⚡ Optimized Approach
**Key Insight:** expand right to satisfy all needs, then contract left while still valid to minimize.
**Complexity:** Time O(n + m), Space O(charset).
```javascript
function solveOptimal(s, t) {
  if (!t.length) return "";
  const need = new Map();
  for (const c of t) need.set(c, (need.get(c) || 0) + 1);
  let have = 0, required = need.size;
  let left = 0, best = [Infinity, 0, 0];   // [len, l, r]
  const window = new Map();
  for (let right = 0; right < s.length; right++) {
    const c = s[right];
    window.set(c, (window.get(c) || 0) + 1);
    if (need.has(c) && window.get(c) === need.get(c)) have++;
    while (have === required) {            // valid → try to shrink
      if (right - left + 1 < best[0]) best = [right - left + 1, left, right];
      const lc = s[left];
      window.set(lc, window.get(lc) - 1);
      if (need.has(lc) && window.get(lc) < need.get(lc)) have--;
      left++;
    }
  }
  return best[0] === Infinity ? "" : s.slice(best[1], best[2] + 1);
}
```

#### 🧪 Walkthrough
`s="ADOBECODEBANC", t="ABC"` → smallest valid window `"BANC"`.

#### 🔁 Variations & Follow-ups
- Full sliding-window treatment in folder 06.

---

### 11. Roman to Integer
**Difficulty:** Easy · **Asked at:** Amazon, Microsoft · **LeetCode #:** 13

#### 📋 Problem Statement
Convert a Roman numeral string to an integer.

#### 🔍 Pattern Recognition
- "convert symbols left-to-right with a subtraction rule" → linear scan; subtract when a smaller value precedes a larger.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(s) {
  const val = { I:1, V:5, X:10, L:50, C:100, D:500, M:1000 };
  let total = 0;
  for (let i = 0; i < s.length; i++) {
    const cur = val[s[i]], next = val[s[i + 1]] || 0;
    total += cur < next ? -cur : cur;  // IV: I before V → subtract
  }
  return total;
}
```

#### 🧪 Walkthrough
`"MCMXCIV"` → 1000 −100+1000 −10+100 −1+5 = 1994.

#### 🔁 Variations & Follow-ups
- **Integer to Roman** (LC 12): greedy with value/symbol pairs descending.

---

### 12. Count and Say
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 38

#### 📋 Problem Statement
`countAndSay(1)="1"`; each term describes the previous via run-length (e.g., "1"→"11"→"21"→"1211").

#### 🔍 Pattern Recognition
- "describe runs of characters" → **run-length encoding** via linear scan.

#### ⚡ Optimized Approach
**Complexity:** Time O(n · L), Space O(L).
```javascript
function solveOptimal(n) {
  let s = "1";
  for (let k = 1; k < n; k++) {
    const parts = [];
    let i = 0;
    while (i < s.length) {
      let j = i;
      while (j < s.length && s[j] === s[i]) j++; // run of same digit
      parts.push((j - i) + s[i]);                // count + digit
      i = j;
    }
    s = parts.join('');
  }
  return s;
}
```

#### 🧪 Walkthrough
n=4: "1"→"11"(one 1)→"21"(two 1s)→"1211"(one 2, one 1).

#### 🔁 Variations & Follow-ups
- Pure simulation; no shortcut — the sequence is defined recursively.

➡️ Next: [03 · Advanced & Extras](./03-advanced-and-extras.md)
