# Tries — Advanced Topics & Extras

## 🚀 Advanced Patterns

### 1. Binary Trie (maximize/minimize XOR)
Insert numbers bit-by-bit (MSB→LSB) as a depth-32 trie. To maximize XOR for a query, greedily walk
toward the **opposite** bit at each level. Solves "Maximum XOR of Two Numbers" (LC 421) and XOR-range
queries in O(32·n).
```javascript
// each node has children[0], children[1]; insert bits from bit 31 down to 0
```

### 2. Trie + DFS backtracking (multi-pattern grid/string search)
Word Search II drives many words at once through one DFS; prune branches with no matching prefix. The
same idea powers Aho-Corasick-style multi-pattern matching.

### 3. Suffix trie / reversed insertion
For suffix queries ("does any word end with…"), insert reversed words. StreamChecker (LC 1032)
inserts reversed words and checks the recent stream suffix.

### 4. Compressed trie (radix tree)
Merge chains of single-child nodes into one edge labeled with a substring → less memory, used in IP
routing tables and some autocompletes.

### 5. Trie with ranking / counts
Store frequency or top-k completions at nodes for autocomplete ranking (e.g., "Search Autocomplete
System," LC 642).

### 6. Aho-Corasick (multi-pattern automaton)
A trie augmented with failure links to match many patterns in one O(n + matches) pass — advanced, but
worth naming when asked about searching many patterns in a text.

---

## 🧠 Edge Cases to Always Check

- **Empty string** insert/search — decide whether `""` is a valid word (often `root.isEnd`).
- **Single character words**.
- **Duplicate inserts** — idempotent; don't double-count unless tracking frequency.
- **search vs startsWith** — `isEnd` required only for exact search.
- **Wildcard with many `.`** — exponential branching; prune.
- **Case sensitivity / non-letter characters** — choose Map (any char) vs 26-array (lowercase only).
- **Memory** — large dictionaries; consider arrays or compression.

---

## 🔗 Hybrid Problems

1. **Word Search II** = Trie + DFS Backtracking + Grid (folder 11).
2. **Maximum XOR of Two Numbers** = Binary Trie + Bit Manipulation (folder 21).
3. **Add and Search Words** = Trie + Wildcard DFS.
4. **StreamChecker** = Reversed Trie + streaming.
5. **Replace Words / Longest Word** = Trie + greedy/DFS traversal.
6. **Concatenated Words** = Trie/DP word-break over a dictionary (folder 19).

---

## 🎯 Google / Meta / Amazon Specific Patterns

- **Google:** Word Search II, Maximum XOR (binary trie), Autocomplete System — trie + DFS/bit tricks with pruning.
- **Meta:** Implement Trie, Add and Search Words — clean implementations, wildcard handling.
- **Amazon:** Replace Words, Map Sum Pairs, Search Suggestions System (LC 1268) — prefix queries with payloads/ranking.

---

## ⏱️ Time Management in Interviews

- **Clarify (1 min):** alphabet (lowercase only? Unicode?), need prefix queries or just membership, case sensitivity.
- **Justify the trie out loud:** "Because we need prefix queries / search many words sharing prefixes, a trie beats repeated hashset/scan."
- **Pick the node representation:** Map (general) vs 26-array (fast lowercase).
- **For grid/wildcard,** mention pruning to keep it tractable.
- **Test:** empty word, single char, search vs startsWith, missing prefix.

---

## 📝 Template to Memorize

**Trie node + insert/walk (object-based, concise):**
```javascript
const root = {};
function insert(word) {
  let node = root;
  for (const ch of word) node = (node[ch] ??= {});
  node.isEnd = true;
}
function walk(str) {                 // returns end node or null
  let node = root;
  for (const ch of str) { if (!node[ch]) return null; node = node[ch]; }
  return node;
}
// search: walk(word)?.isEnd === true ;  startsWith: walk(prefix) !== null
```

---

## 🔄 Similar Topics — How to Distinguish

| Need | Trie? | Use instead | Why |
|------|-------|-------------|-----|
| **prefix / autocomplete** queries | ✅ | hashset | set can't answer prefixes |
| exact membership only | ❌ | **HashSet** | simpler, less memory |
| many words searched in a grid | ✅ trie + DFS | per-word search | shares prefix work, prunes |
| max/min **XOR** of numbers | ✅ **binary trie** | sorting/brute | greedy bit walk |
| single-string substring search | ❌ | **KMP / sliding window** | trie is for sets of words |
| ordered iteration of words | ⚠️ DFS sorted children | **sorted list / BST** | trie can but it's indirect |

> Rule: **prefix queries / many shared-prefix words → trie; exact membership → hashset; XOR-of-numbers → binary trie; single-string matching → KMP.**

➡️ Next module: [18 · Graphs](../18-graphs/01-concepts-and-patterns.md)
