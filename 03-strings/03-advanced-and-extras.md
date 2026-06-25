# Strings — Advanced Topics & Extras

## 🚀 Advanced Patterns

### 1. KMP (Knuth–Morris–Pratt) — O(n+m) substring search
Naive search is O(n·m). KMP precomputes a "failure/LPS" array so on a mismatch you don't re-scan.
```javascript
function kmpSearch(text, pat) {
  const lps = buildLPS(pat);
  let i = 0, j = 0;
  while (i < text.length) {
    if (text[i] === pat[j]) { i++; j++; if (j === pat.length) return i - j; }
    else if (j > 0) j = lps[j - 1];   // fall back using the table, don't move i
    else i++;
  }
  return -1;
}
function buildLPS(pat) {               // lps[i] = longest proper prefix that is also a suffix
  const lps = new Array(pat.length).fill(0);
  let len = 0, i = 1;
  while (i < pat.length) {
    if (pat[i] === pat[len]) lps[i++] = ++len;
    else if (len > 0) len = lps[len - 1];
    else lps[i++] = 0;
  }
  return lps;
}
```

### 2. Rabin–Karp — rolling hash for substring / duplicate detection
Hash a window of length m; slide by removing the leading char's contribution and adding the new one in O(1). Great for "find repeated substring of length L."

### 3. Manacher's Algorithm — O(n) longest palindromic substring
Transforms the string (inserting separators) and reuses mirror information. Rarely required, but know it exists when an interviewer pushes past O(n²).

### 4. Count signature keys — O(k) anagram grouping
Instead of sorting (O(k log k)), build `count[26]` and serialize to a string key. Faster for long words.

### 5. Trie for multi-string prefix problems
When the problem involves many words and prefixes (autocomplete, word search), a trie beats repeated string scans (folder 17).

---

## 🧠 Edge Cases to Always Check

- **Empty string** `""` and **single character**.
- **All same characters** (`"aaaa"`) — palindrome/window logic.
- **Mixed case / punctuation / spaces** — normalize first for palindrome/anagram.
- **Leading/trailing/multiple spaces** — reverse-words, parsing.
- **Unicode / surrogate pairs** — `s.length` counts UTF-16 units, not characters; use `[...s]`.
- **Numeric overflow in parsing** (atoi) — clamp during accumulation.
- **Non-alphabetic characters** when assuming `a–z` for a 26-array.

---

## 🔗 Hybrid Problems

1. **Group Anagrams** = Strings + HashMap (canonical key) (folder 04).
2. **Longest Substring Without Repeating** = Strings + Sliding Window + HashMap (folder 06).
3. **Word Break** = Strings + DP + (optionally) a set/trie dictionary (folder 19).
4. **Word Search II** = Strings + Trie + Backtracking on a grid (folders 11, 17, 18).
5. **Palindrome Partitioning** = Strings + Backtracking + palindrome check (folder 11).

---

## 🎯 Google / Meta / Amazon Specific Patterns

- **Google:** parsing/serialization (Encode/Decode), regex/wildcard matching (DP), expects clean edge-case handling and Unicode awareness.
- **Meta:** the high-frequency core — Valid Palindrome, Longest Substring Without Repeating, Group Anagrams, Minimum Window — solved quickly and cleanly, with follow-ups.
- **Amazon:** practical parsing (atoi, reverse words), anagram/palindrome variants; values clear complexity narration.

---

## ⏱️ Time Management in Interviews

- **Clarify (1–2 min):** charset (lowercase only? ASCII? Unicode?), case sensitivity, whitespace handling, in-place vs new string.
- **State the immutability cost** if you're building strings — mention array + join to avoid O(n²).
- **Brute force:** sorting or all-substrings; then move to frequency/window/two-pointers.
- **Test:** empty, single char, all-same, punctuation/case.

**Say out loud:** "Strings are immutable in JS, so I'll accumulate into an array and join once to keep it O(n)."

---

## 📝 Template to Memorize

**Frequency-count comparison** (anagrams, "can form", histograms):
```javascript
const freq = new Array(26).fill(0);
for (const ch of a) freq[ch.charCodeAt(0) - 97]++;
for (const ch of b) freq[ch.charCodeAt(0) - 97]--;
const balanced = freq.every(c => c === 0);
```

**Expand around center** (palindromes):
```javascript
function expand(s, l, r) {
  while (l >= 0 && r < s.length && s[l] === s[r]) { l--; r++; }
  return r - l - 1; // palindrome length centered between original l and r
}
```

---

## 🔄 Similar Topics — How to Distinguish

| Problem feel | Tempting wrong tool | Right tool | Why |
|--------------|---------------------|-----------|-----|
| "same chars, any order" | two pointers | **frequency count** | order doesn't matter, counts do |
| "reads same both ways" | frequency count | **two pointers / expand center** | structure (mirror) matters, not counts |
| "longest/shortest substring with property" | brute substrings | **sliding window** | each char enters/leaves once → O(n) |
| "match pattern with `*`/`.`" | greedy | **DP** | local greedy choices interact; need a table |
| "many words, shared prefixes" | repeated `startsWith` | **trie** | share prefix work across all words |

> Quick rule: **counts → frequency map; mirrors → two pointers; substrings → sliding window; matching/edits → DP; many words/prefixes → trie.**

➡️ Next module: [04 · HashMaps & Sets](../04-hashmaps-and-sets/01-concepts-and-patterns.md)
