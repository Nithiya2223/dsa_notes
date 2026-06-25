# Tries — Concepts & Patterns

## 🧭 What is a Trie?

A **trie** (prefix tree, pronounced "try") is a tree where each **edge represents a character** and
each **path from the root spells a prefix**. Words sharing a prefix share the same path until they
diverge. Tries make **prefix queries** (autocomplete, "is X a prefix of any word?") and dictionary
lookups extremely fast — **O(L)** in the length of the word, independent of how many words are stored.

```
Words: "cat", "car", "card", "dog"

          (root)
          /     \
         c       d
         |       |
         a       o
        / \      |
       t   r     g*
       *   |*
           d
           *        (* = end-of-word marker)
```

---

## 🖥️ How it works in memory

Each trie node holds a **map of children** (character → node) and an **isEnd** flag. Walking a word
follows one child per character — no hashing of the whole string, no scanning a word list.

```
node = {
  children: { 'c': node, 'd': node, ... },  // up to alphabet-size children
  isEnd: false                               // true if a word ends here
}

insert("car"):  root → c → a → r, mark isEnd at 'r'
search("ca"):   root → c → a   (reached, but isEnd? for prefix search we don't care)
```

**Why O(L) per operation:** you take exactly **L steps** (one per character), each an O(1) child
lookup. Compare to storing words in a hashset: membership is O(L) too, but the trie *also* answers
**prefix** queries (which a hashset can't) and shares prefix storage. The trade-off is **memory**:
each node carries a children map, so a trie can use more space than a plain set, especially for sparse
data.

---

## ⚙️ Core Operations & Complexity

| Operation | Time | Space | Why |
|-----------|------|-------|-----|
| Insert word | O(L) | O(L) new nodes worst | One node per new character |
| Search word | O(L) | O(1) | Walk L edges, check isEnd |
| StartsWith (prefix) | O(L) | O(1) | Walk the prefix, no isEnd check |
| Delete word | O(L) | O(1) | Walk + unmark / prune |
| Space (N words, len L) | — | O(Σ · N · L) worst | Σ = alphabet size per node |

> Where a hashset is O(L) for membership only, a trie is O(L) for membership **and** prefix queries,
> and it shares storage for common prefixes — the reason it powers autocomplete and word-search.

---

## 🍎 Analogy

A trie is a **table of contents / index in a phone book organized by spelling**. To find all names
starting with "Jo," you flip to J, then o, and everything under that branch shares the "Jo" prefix —
you don't scan the whole book. Adding "John" reuses the "Jo" path already there. Each letter is a
signpost guiding you down exactly one branch.

---

## 🔍 Pattern Recognition — When to Use This

### Trigger words & phrases
- "**prefix**", "**starts with**", "**autocomplete**", "**search suggestions**" → trie.
- "**dictionary** of words" + many lookups/prefix queries → trie.
- "**word search** in a grid with many words" → trie + DFS backtracking.
- "**wildcard** matching `.`" in a word dictionary → trie + DFS.
- "**longest word** built one char at a time" / "replace words with roots" → trie.
- "**XOR** maximization of numbers" → **binary trie** (bits as edges).

### Problem shape signals
- You're doing **repeated prefix/membership queries** over a set of strings.
- Many words share prefixes (sharing saves time and space).
- A single word lookup would be a hashset — but you need **prefix** semantics → trie.

### Decision flowchart
```mermaid
flowchart TD
    A[String set problem] --> B{Need PREFIX queries / autocomplete?}
    B -->|Yes| C[Trie]
    B -->|No| D{Only exact membership?}
    D -->|Yes| E[HashSet is simpler]
    A --> F{Many words searched in a grid?}
    F -->|Yes| G[Trie + DFS backtracking (Word Search II)]
    A --> H{Wildcard '.' matching in a dictionary?}
    H -->|Yes| I[Trie + DFS over children]
    A --> J{Maximize XOR of pairs?}
    J -->|Yes| K[Binary Trie of bits]
```

---

## 🧩 Core Patterns in This Topic

### 1. Standard Insert / Search / StartsWith
- **When:** dictionary, autocomplete prefix checks.
- The bread-and-butter trie (implementation below).

### 2. Trie + DFS Backtracking (multi-word grid search)
- **When:** Word Search II — insert all words into a trie, DFS the grid following trie edges, prune dead branches.

### 3. Trie + Wildcard DFS
- **When:** "Add and Search Words" with `.` → on `.`, recurse into **all** children.

### 4. Suffix / Reversed Trie
- **When:** suffix queries — insert reversed words (e.g., StreamChecker).

### 5. Binary Trie (bitwise)
- **When:** "maximum XOR of two numbers" — insert 32-bit representations; greedily pick opposite bits.

### 6. Trie with Counts / Payloads
- **When:** count words with a prefix, store frequencies/values at end nodes (Map Sum Pairs, autocomplete ranking).

---

## 🔧 JavaScript Implementation (a Trie from scratch)

```javascript
class TrieNode {
  constructor() {
    this.children = new Map(); // char -> TrieNode
    this.isEnd = false;        // true if a word ends here
  }
}

class Trie {
  constructor() { this.root = new TrieNode(); }

  insert(word) {                       // O(L)
    let node = this.root;
    for (const ch of word) {
      if (!node.children.has(ch)) node.children.set(ch, new TrieNode());
      node = node.children.get(ch);    // descend, creating nodes as needed
    }
    node.isEnd = true;                 // mark the end of a complete word
  }

  search(word) {                       // O(L) — exact word must exist
    const node = this._walk(word);
    return node !== null && node.isEnd;
  }

  startsWith(prefix) {                 // O(L) — any word with this prefix
    return this._walk(prefix) !== null;
  }

  _walk(str) {                         // walk the path; return the end node or null
    let node = this.root;
    for (const ch of str) {
      if (!node.children.has(ch)) return null;
      node = node.children.get(ch);
    }
    return node;
  }
}
```

For fixed lowercase alphabets, an array of 26 children is faster than a Map:
```javascript
class FastTrieNode { constructor() { this.children = new Array(26).fill(null); this.isEnd = false; } }
// index: ch.charCodeAt(0) - 97
```

---

## ⚠️ Common Mistakes & Pitfalls

1. **Confusing `search` with `startsWith`.** `search` requires `isEnd` true at the final node;
   `startsWith` only requires the path to exist.

2. **Forgetting the `isEnd` flag.** Without it you can't distinguish a stored word from a mere prefix
   ("car" present vs "ca" only a prefix).

3. **Re-creating nodes on insert.** Check `children.has(ch)` before adding, or you wipe existing
   branches.

4. **Using a trie when a hashset suffices.** If you only need exact membership (no prefixes), a `Set`
   is simpler and lighter. Use a trie for prefix semantics or shared-prefix savings.

5. **Memory blowup.** Each node's children map adds overhead; for large alphabets/sparse data this can
   be heavy. Use arrays for fixed small alphabets.

6. **Wildcard search without recursing all children.** For `.`, you must try **every** child branch,
   not just one.

---

## 🔗 How This Connects to Other Topics

- **Strings** — tries are the multi-word specialist (folder 03).
- **Backtracking / DFS** — Word Search II combines trie + grid DFS (folder 11).
- **HashMaps** — children are maps; tries vs hashsets is a common comparison (folder 04).
- **Bit Manipulation** — binary tries for XOR problems (folder 21).
- **Trees** — a trie is a specialized tree (folder 14).

---

## 📚 Prerequisites

- [Trees — Concepts](../14-trees/01-concepts-and-patterns.md).
- [HashMaps & Sets](../04-hashmaps-and-sets/01-concepts-and-patterns.md) — for children maps and the set comparison.
- [Recursion & Backtracking](../11-recursion-and-backtracking/01-concepts-and-patterns.md) — for grid/wildcard DFS.

➡️ Practice: [02 · Interview Questions](./02-interview-questions.md)
