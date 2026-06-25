# Tries — Interview Questions

## 📊 Problem Difficulty Map

| # | Problem | Difficulty | Companies | Pattern Used |
|---|---------|------------|-----------|--------------|
| 1 | Implement Trie (Prefix Tree) | Medium | Amazon, Google, Meta | Standard trie |
| 2 | Design Add and Search Words | Medium | Amazon, Meta | Trie + wildcard DFS |
| 3 | Word Search II | Hard | Amazon, Google | Trie + grid DFS |
| 4 | Replace Words | Medium | Amazon, Google | Trie shortest-root |
| 5 | Map Sum Pairs | Medium | Amazon | Trie with payload |
| 6 | Longest Word in Dictionary | Medium | Google, Amazon | Trie + buildable check |

---

## Problems

---

### 1. Implement Trie (Prefix Tree)
**Difficulty:** Medium · **Asked at:** Amazon, Google, Meta · **LeetCode #:** 208

#### 📋 Problem Statement
Implement `insert`, `search` (exact word), and `startsWith` (prefix).

#### 🔍 Pattern Recognition
- "implement prefix tree" → the **standard trie**.

#### ⚡ Optimized Approach
**Complexity:** each op O(L), Space O(total chars).
```javascript
class Trie {
  constructor() { this.root = {}; }
  insert(word) {
    let node = this.root;
    for (const ch of word) node = (node[ch] ??= {});
    node.isEnd = true;
  }
  _walk(str) {
    let node = this.root;
    for (const ch of str) { if (!node[ch]) return null; node = node[ch]; }
    return node;
  }
  search(word) { const n = this._walk(word); return !!n && !!n.isEnd; }
  startsWith(prefix) { return this._walk(prefix) !== null; }
}
```

#### 🧪 Walkthrough
insert("apple"); search("apple")→true; search("app")→false; startsWith("app")→true.

#### 🔁 Variations & Follow-ups
- Use a 26-array for speed on lowercase input.

---

### 2. Design Add and Search Words Data Structure
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 211

#### 📋 Problem Statement
`addWord(word)`; `search(word)` where `.` matches any single character.

#### 🔍 Pattern Recognition
- "wildcard `.` matching in a dictionary" → trie + **DFS that branches on `.`**.

#### ⚡ Optimized Approach
**Complexity:** add O(L); search O(L) average, O(26^d) worst with many dots.
```javascript
class WordDictionary {
  constructor() { this.root = {}; }
  addWord(word) {
    let node = this.root;
    for (const ch of word) node = (node[ch] ??= {});
    node.isEnd = true;
  }
  search(word) {
    const dfs = (node, i) => {
      if (i === word.length) return !!node.isEnd;
      const ch = word[i];
      if (ch === '.') {                       // try every child
        for (const key in node) {
          if (key !== 'isEnd' && dfs(node[key], i + 1)) return true;
        }
        return false;
      }
      return node[ch] ? dfs(node[ch], i + 1) : false;
    };
    return dfs(this.root, 0);
  }
}
```

#### 🧪 Walkthrough
add "bad","dad","mad"; search "b.."→true; search ".ad"→true; search "pad"→false.

#### 🔁 Variations & Follow-ups
- Multiple dots can blow up — prune aggressively.

---

### 3. Word Search II
**Difficulty:** Hard · **Asked at:** Amazon, Google · **LeetCode #:** 212

#### 📋 Problem Statement
Find all words from a list that exist as adjacent paths in a grid.

#### 🔍 Pattern Recognition
- "many words in a grid" → **trie of words + DFS** over the grid following trie edges (prune dead prefixes).

#### 🐌 Brute Force
Run Word Search I for each word → O(W · m·n·4^L). Too slow for many words.

#### ⚡ Optimized Approach
**Key Insight:** one DFS over the grid drives multiple words simultaneously via the trie; stop a branch as soon as no word has that prefix.
**Complexity:** Time O(m·n·4^L), Space O(total chars).
```javascript
function solveOptimal(board, words) {
  const root = {};
  for (const w of words) {                  // build trie
    let node = root;
    for (const ch of w) node = (node[ch] ??= {});
    node.word = w;                          // store the full word at the end
  }
  const res = [], m = board.length, n = board[0].length;
  const dfs = (r, c, node) => {
    if (r < 0 || c < 0 || r >= m || c >= n) return;
    const ch = board[r][c];
    const next = node[ch];
    if (!next) return;                      // no word has this prefix → prune
    if (next.word) { res.push(next.word); next.word = null; } // found; avoid dups
    board[r][c] = '#';                      // mark visited
    dfs(r+1,c,next); dfs(r-1,c,next); dfs(r,c+1,next); dfs(r,c-1,next);
    board[r][c] = ch;                       // restore
  };
  for (let r = 0; r < m; r++) for (let c = 0; c < n; c++) dfs(r, c, root);
  return res;
}
```

#### 🧪 Walkthrough
Grid + ["oath","pea","eat","rain"] → returns the words whose paths exist.

#### 🔁 Variations & Follow-ups
- Prune empty trie branches as you find words for extra speed.

---

### 4. Replace Words
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 648

#### 📋 Problem Statement
Given roots and a sentence, replace each word with the shortest root that is its prefix.

#### 🔍 Pattern Recognition
- "shortest root prefix" → trie of roots; for each word, walk until you hit a root's end.

#### ⚡ Optimized Approach
**Complexity:** Time O(total chars), Space O(roots).
```javascript
function solveOptimal(dictionary, sentence) {
  const root = {};
  for (const w of dictionary) {
    let node = root;
    for (const ch of w) node = (node[ch] ??= {});
    node.isEnd = true;
  }
  const replace = (word) => {
    let node = root, prefix = '';
    for (const ch of word) {
      if (!node[ch]) break;
      prefix += ch; node = node[ch];
      if (node.isEnd) return prefix;       // shortest root found
    }
    return word;                            // no root → keep original
  };
  return sentence.split(' ').map(replace).join(' ');
}
```

#### 🧪 Walkthrough
roots ["cat","bat","rat"], "the cattle was rattled" → "the cat was rat".

#### 🔁 Variations & Follow-ups
- Return at the first `isEnd` to guarantee the *shortest* root.

---

### 5. Map Sum Pairs
**Difficulty:** Medium · **Asked at:** Amazon · **LeetCode #:** 677

#### 📋 Problem Statement
`insert(key, val)`; `sum(prefix)` returns the sum of values for all keys with that prefix.

#### 🔍 Pattern Recognition
- "sum of values by prefix" → trie storing values at end nodes; sum the subtree under the prefix.

#### ⚡ Optimized Approach
**Complexity:** insert O(L); sum O(L + subtree).
```javascript
class MapSum {
  constructor() { this.root = {}; this.vals = new Map(); }
  insert(key, val) {
    let node = this.root;
    for (const ch of key) node = (node[ch] ??= {});
    node.val = val;                          // overwrite is fine; we sum subtree
  }
  sum(prefix) {
    let node = this.root;
    for (const ch of prefix) { if (!node[ch]) return 0; node = node[ch]; }
    let total = 0;                            // DFS the subtree summing values
    const dfs = (n) => { if (n.val) total += n.val; for (const k in n) if (k !== 'val') dfs(n[k]); };
    dfs(node);
    return total;
  }
}
```

#### 🧪 Walkthrough
insert("apple",3), insert("app",2); sum("ap")→5.

#### 🔁 Variations & Follow-ups
- Maintain a running prefix-sum delta on insert for O(L) sum (handle key updates).

---

### 6. Longest Word in Dictionary
**Difficulty:** Medium · **Asked at:** Google, Amazon · **LeetCode #:** 720

#### 📋 Problem Statement
Find the longest word that can be built one character at a time, each prefix also a word; ties → lexicographically smallest.

#### 🔍 Pattern Recognition
- "buildable one char at a time" → trie where every prefix node is `isEnd`; DFS for the longest valid path.

#### ⚡ Optimized Approach
**Complexity:** Time O(total chars), Space O(total chars).
```javascript
function solveOptimal(words) {
  const root = {};
  for (const w of words) {
    let node = root;
    for (const ch of w) node = (node[ch] ??= {});
    node.word = w;
  }
  let best = "";
  const dfs = (node) => {
    for (const ch of Object.keys(node).sort()) {  // sorted → lexicographically smallest first
      if (ch === 'word') continue;
      const child = node[ch];
      if (child.word !== undefined) {              // every prefix step must be a word
        if (child.word.length > best.length) best = child.word;
        dfs(child);
      }
    }
  };
  dfs(root);
  return best;
}
```

#### 🧪 Walkthrough
`["w","wo","wor","worl","world"]` → "world" (each prefix is present).

#### 🔁 Variations & Follow-ups
- Sorting children keys ensures the lexicographically smallest tie-break.

➡️ Next: [03 · Advanced & Extras](./03-advanced-and-extras.md)
