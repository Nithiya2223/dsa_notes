# Strings — Concepts & Patterns

## 🧭 What is a String?

A **string** is an ordered sequence of characters. Conceptually it's an array of characters, and
most array techniques apply. The crucial twist in JavaScript: **strings are immutable** — you can't
change a character in place; any "edit" produces a brand-new string.

```javascript
const s = "hello";
s[0];          // 'h'  — index access works
s[0] = 'H';    // silently fails — strings are immutable
s.length;      // 5
"a" + "b";     // "ab" — concatenation creates a NEW string
```

---

## 🖥️ How it works in memory

A string is stored as a contiguous block of character-code units (in JS, UTF-16 code units). Like
an array, indexing is O(1). But because strings are **immutable**, operations that "modify" them
actually **allocate a new string and copy**.

```
 "hello"
 index:  0   1   2   3   4
        +---+---+---+---+---+
        | h | e | l | l | o |
        +---+---+---+---+---+
 access s[2] -> O(1) (index math)

 "hello" + "!"  -> allocate 6-char block, copy "hello", append "!"  -> O(n)
```

**Why this matters:** building a string by repeated `+=` inside a loop is **O(n²)** — each `+=`
copies the whole accumulated string. Push characters into an **array** and `join('')` once → O(n).

```
BAD:  let s=""; for c in chars: s += c;   // each += copies -> O(n^2)
GOOD: const parts=[]; for c: parts.push(c); parts.join('');  // O(n)
```

---

## ⚙️ Core Operations & Complexity

| Operation | Time | Space | Why |
|-----------|------|-------|-----|
| Access `s[i]` / `charCodeAt` | O(1) | O(1) | Contiguous code units, index math |
| Length `s.length` | O(1) | O(1) | Stored with the string |
| Concatenate `a + b` | O(n+m) | O(n+m) | Must allocate & copy both |
| Substring `slice/substring` | O(k) | O(k) | Copies k characters |
| Search `indexOf/includes` | O(n·m) | O(1) | Naive substring match |
| Compare `===` | O(n) | O(1) | Compare char by char |
| Split / join | O(n) | O(n) | One pass |
| Build via array + join | O(n) | O(n) | Avoids O(n²) `+=` |
| Reverse (`split.reverse.join`) | O(n) | O(n) | New array + new string |

---

## 🍎 Analogy

A string is a **printed word on a label**. You can read any letter instantly (O(1) access), but you
can't erase one letter and squeeze in another — you must **print a whole new label** (immutability →
O(n) to "edit"). If you keep reprinting the label for every letter you add, you waste a ton of
labels (the O(n²) `+=` trap).

---

## 🔍 Pattern Recognition — When to Use This

### Trigger words & phrases
- "anagram" / "permutation of" → **frequency count** (array of 26 / hashmap).
- "palindrome" → **two pointers** from both ends, or expand-around-center.
- "longest substring without repeating / with at most k distinct" → **sliding window**.
- "group / categorize words" → **hashmap keyed by a canonical form** (sorted string or count signature).
- "parse / convert" (atoi, roman) → careful **linear scan** with state.
- "longest common prefix" → vertical scan or sorting.
- "pattern matching / wildcard / regex" → **dynamic programming** (folder 19).

### Problem shape signals
- **Input:** one or two strings (or an array of strings).
- **Asked to:** validate (palindrome/anagram), transform, find longest/shortest substring, count, or group.
- **Constraints:** lowercase-only → fixed 26-size frequency array; ASCII → 128; Unicode → hashmap.

### Decision flowchart
```mermaid
flowchart TD
    A[String problem] --> B{Comparing two strings for same chars?}
    B -->|Yes| C[Frequency count / sorted key → Anagram]
    B -->|No| D{Reads same forwards & backwards?}
    D -->|Yes| E[Two Pointers or Expand-Around-Center → Palindrome]
    D -->|No| F{Contiguous substring with a property?}
    F -->|Yes| G[Sliding Window]
    F -->|No| H{Group/bucket words?}
    H -->|Yes| I[HashMap keyed by canonical form]
    H -->|No| J{Parse/convert character by character?}
    J -->|Yes| K[Linear scan with state]
    J -->|No| L[Consider DP for matching/edit problems]
```

---

## 🧩 Core Patterns in This Topic

### 1. Frequency Counting
- **What:** count characters with a 26-size array (lowercase) or a Map.
- **When:** anagrams, "can form," character histograms.
- **Template:**
  ```javascript
  const freq = new Array(26).fill(0);
  for (const ch of s) freq[ch.charCodeAt(0) - 97]++;  // 'a' = 97
  ```

### 2. Two Pointers (palindrome / reversal)
- **When:** check or build palindromes, reverse in place (on a char array).
- **Template:**
  ```javascript
  let l = 0, r = s.length - 1;
  while (l < r) { if (s[l] !== s[r]) return false; l++; r--; }
  ```

### 3. Expand Around Center
- **When:** longest palindromic substring / count palindromes.
- **Template:**
  ```javascript
  function expand(s, l, r) {
    while (l >= 0 && r < s.length && s[l] === s[r]) { l--; r++; }
    return r - l - 1; // length of palindrome
  }
  ```

### 4. Sliding Window
- **When:** longest/shortest substring with a constraint (no repeats, k distinct).
- See folder 06 for the full template.

### 5. Canonical-Key Hashing (grouping)
- **When:** group anagrams / categorize.
- **Template:**
  ```javascript
  const key = [...s].sort().join('');     // anagrams share a sorted key
  // or a count signature like "1#0#2#..." for O(n) keys
  ```

### 6. Character-by-Character Parsing (state machine)
- **When:** atoi, roman numerals, number/expression parsing.
- Maintain index, accumulate, handle signs/edge characters explicitly.

---

## 🔧 JavaScript Implementation (string utilities from scratch)

```javascript
// Reverse a string (strings are immutable, so go through an array)
function reverse(s) {
  return s.split('').reverse().join('');     // O(n) time & space
}

// Check anagram via frequency counting — O(n) time, O(1) space (26 letters)
function isAnagram(a, b) {
  if (a.length !== b.length) return false;
  const freq = new Array(26).fill(0);
  for (let i = 0; i < a.length; i++) {
    freq[a.charCodeAt(i) - 97]++;            // count from a
    freq[b.charCodeAt(i) - 97]--;            // discount from b
  }
  return freq.every(c => c === 0);           // all balanced → anagram
}

// Efficient string building — O(n), not O(n^2)
function repeatBuild(words) {
  const parts = [];
  for (const w of words) parts.push(w);      // push is O(1) amortized
  return parts.join(' ');                    // single allocation
}

// Naive substring search — O(n*m). (KMP gets O(n+m); see advanced file.)
function indexOf(text, pat) {
  for (let i = 0; i + pat.length <= text.length; i++) {
    let j = 0;
    while (j < pat.length && text[i + j] === pat[j]) j++;
    if (j === pat.length) return i;
  }
  return -1;
}
```

---

## ⚠️ Common Mistakes & Pitfalls

1. **O(n²) string building with `+=`.** Each `+=` copies the whole string. Use an array + `join('')`.

2. **Trying to mutate a string.** `s[0]='x'` does nothing. Convert to an array, mutate, `join('')`.

3. **`charCodeAt` offset errors.** Lowercase `'a'` is 97, uppercase `'A'` is 65, `'0'` is 48. Mixing them corrupts the frequency index.

4. **Assuming ASCII when input is Unicode.** Emoji and many characters are **surrogate pairs** (2 code units). `s.length` and indexing can split them. Use `[...s]` (spread) or `Array.from(s)` for code-point iteration when needed.

5. **Forgetting case/space normalization in palindrome/anagram problems.** "A man, a plan…" needs lowercasing and stripping non-alphanumerics first.

6. **`split('')` on Unicode.** It splits by UTF-16 unit and can break emoji; prefer `[...s]` for true characters.

---

## 🔗 How This Connects to Other Topics

- **HashMaps** — frequency counts and grouping (folder 04).
- **Two Pointers** — palindromes, reversals (folder 05).
- **Sliding Window** — substring problems (folder 06).
- **Dynamic Programming** — edit distance, regex/wildcard matching, LCS (folder 19).
- **Tries** — prefix/dictionary problems on many strings (folder 17).
- **Sorting** — canonical anagram keys; sorting word lists.

---

## 📚 Prerequisites

- [Arrays — Concepts & Patterns](../02-arrays/01-concepts-and-patterns.md) — strings are arrays of chars.
- [How Memory Works](../01-foundations/01-how-memory-works.md) — to understand immutability cost.
- [How To Think About Problems](../01-foundations/07-how-to-think-about-problems.md).

➡️ Practice: [02 · Interview Questions](./02-interview-questions.md)
