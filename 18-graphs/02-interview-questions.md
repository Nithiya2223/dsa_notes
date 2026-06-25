# Graphs — Interview Questions

## 📊 Problem Difficulty Map

| # | Problem | Difficulty | Companies | Pattern Used |
|---|---------|------------|-----------|--------------|
| 1 | Number of Islands | Medium | Amazon, Meta, Google | Grid DFS/BFS |
| 2 | Clone Graph | Medium | Amazon, Meta | DFS/BFS + hashmap |
| 3 | Max Area of Island | Medium | Amazon, Google | Grid DFS |
| 4 | Pacific Atlantic Water Flow | Medium | Amazon, Google | Multi-source DFS |
| 5 | Surrounded Regions | Medium | Amazon | Border DFS |
| 6 | Rotting Oranges | Medium | Amazon, Meta | Multi-source BFS |
| 7 | Walls and Gates | Medium | Amazon, Google | Multi-source BFS |
| 8 | Course Schedule | Medium | Amazon, Meta, Google | Cycle detection / topo |
| 9 | Course Schedule II | Medium | Amazon, Meta | Topological sort |
| 10 | Redundant Connection | Medium | Amazon, Google | Union-Find |
| 11 | Number of Connected Components | Medium | Amazon, Google | Union-Find / DFS |
| 12 | Graph Valid Tree | Medium | Amazon, Meta | Union-Find |
| 13 | Word Ladder | Hard | Amazon, Meta, Google | BFS shortest path |
| 14 | Alien Dictionary | Hard | Amazon, Meta, Google | Topological sort |
| 15 | Swim in Rising Water | Hard | Google | Dijkstra / binary search |

---

## Problems

---

### 1. Number of Islands
**Difficulty:** Medium · **Asked at:** Amazon, Meta, Google · **LeetCode #:** 200

#### 📋 Problem Statement
Count islands ('1' land, '0' water) in a grid; adjacency is 4-directional.

#### 🔍 Pattern Recognition
- "count connected regions in a grid" → grid **DFS/BFS**, sink visited land.

#### ⚡ Optimized Approach
**Complexity:** Time O(m·n), Space O(m·n) worst (recursion/queue).
```javascript
function solveOptimal(grid) {
  const m = grid.length, n = grid[0].length;
  let count = 0;
  const dfs = (r, c) => {
    if (r < 0 || c < 0 || r >= m || c >= n || grid[r][c] !== '1') return;
    grid[r][c] = '0';                       // mark visited
    dfs(r+1,c); dfs(r-1,c); dfs(r,c+1); dfs(r,c-1);
  };
  for (let r = 0; r < m; r++)
    for (let c = 0; c < n; c++)
      if (grid[r][c] === '1') { count++; dfs(r, c); }
  return count;
}
```

#### 🧪 Walkthrough
Each unvisited '1' starts a DFS that sinks the whole island; count increments per island.

#### 🔁 Variations & Follow-ups
- BFS to avoid deep recursion; Union-Find alternative.

---

### 2. Clone Graph
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 133

#### 📋 Problem Statement
Deep copy a connected undirected graph (each node has `val` and `neighbors`).

#### 🔍 Pattern Recognition
- "deep copy a graph" → traverse + **hashmap old→new** to avoid recloning/cycles.

#### ⚡ Optimized Approach
**Complexity:** Time O(V+E), Space O(V).
```javascript
function solveOptimal(node) {
  if (!node) return null;
  const map = new Map();
  const dfs = (cur) => {
    if (map.has(cur)) return map.get(cur);
    const copy = { val: cur.val, neighbors: [] };
    map.set(cur, copy);                              // record before recursing (handles cycles)
    for (const nb of cur.neighbors) copy.neighbors.push(dfs(nb));
    return copy;
  };
  return dfs(node);
}
```

#### 🧪 Walkthrough
Map prevents infinite recursion on cycles; each node cloned once.

#### 🔁 Variations & Follow-ups
- BFS version uses the same map.

---

### 3. Max Area of Island
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 695

#### 📋 Problem Statement
Return the size of the largest island.

#### 🔍 Pattern Recognition
- "largest connected region" → DFS returning the area.

#### ⚡ Optimized Approach
**Complexity:** Time O(m·n), Space O(m·n).
```javascript
function solveOptimal(grid) {
  const m = grid.length, n = grid[0].length;
  const dfs = (r, c) => {
    if (r < 0 || c < 0 || r >= m || c >= n || grid[r][c] !== 1) return 0;
    grid[r][c] = 0;
    return 1 + dfs(r+1,c) + dfs(r-1,c) + dfs(r,c+1) + dfs(r,c-1);
  };
  let best = 0;
  for (let r = 0; r < m; r++) for (let c = 0; c < n; c++) best = Math.max(best, dfs(r, c));
  return best;
}
```

#### 🧪 Walkthrough
Each DFS returns its island's area; track the max.

#### 🔁 Variations & Follow-ups
- Count islands with a specific property by accumulating in DFS.

---

### 4. Pacific Atlantic Water Flow
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 417

#### 📋 Problem Statement
Cells where water can flow to **both** the Pacific (top/left) and Atlantic (bottom/right) edges (water flows to equal/lower neighbors).

#### 🔍 Pattern Recognition
- "reach both oceans" → **reverse DFS from each ocean's border**; intersect the reachable sets.

#### ⚡ Optimized Approach
**Key Insight:** instead of testing every cell, flood *inward* from each ocean's edges (going to ≥ height neighbors), then take the intersection.
**Complexity:** Time O(m·n), Space O(m·n).
```javascript
function solveOptimal(heights) {
  const m = heights.length, n = heights[0].length;
  const pac = new Set(), atl = new Set();
  const dfs = (r, c, seen, prev) => {
    const key = r + ',' + c;
    if (r < 0 || c < 0 || r >= m || c >= n || seen.has(key) || heights[r][c] < prev) return;
    seen.add(key);
    dfs(r+1,c,seen,heights[r][c]); dfs(r-1,c,seen,heights[r][c]);
    dfs(r,c+1,seen,heights[r][c]); dfs(r,c-1,seen,heights[r][c]);
  };
  for (let r = 0; r < m; r++) { dfs(r,0,pac,-Infinity); dfs(r,n-1,atl,-Infinity); }
  for (let c = 0; c < n; c++) { dfs(0,c,pac,-Infinity); dfs(m-1,c,atl,-Infinity); }
  const res = [];
  for (let r = 0; r < m; r++) for (let c = 0; c < n; c++)
    if (pac.has(r+','+c) && atl.has(r+','+c)) res.push([r, c]);
  return res;
}
```

#### 🧪 Walkthrough
Border-seeded DFS marks cells that can reach each ocean; cells in both sets are answers.

#### 🔁 Variations & Follow-ups
- Reverse-flood is the key trick to avoid per-cell O(m·n) searches.

---

### 5. Surrounded Regions
**Difficulty:** Medium · **Asked at:** Amazon · **LeetCode #:** 130

#### 📋 Problem Statement
Capture all 'O' regions fully surrounded by 'X' (flip them to 'X'); border-connected 'O's survive.

#### 🔍 Pattern Recognition
- "regions not touching the border" → **DFS from border 'O's** to mark survivors, then flip the rest.

#### ⚡ Optimized Approach
**Complexity:** Time O(m·n), Space O(m·n).
```javascript
function solveOptimal(board) {
  const m = board.length, n = board[0].length;
  const dfs = (r, c) => {
    if (r < 0 || c < 0 || r >= m || c >= n || board[r][c] !== 'O') return;
    board[r][c] = 'S';                       // mark safe (border-connected)
    dfs(r+1,c); dfs(r-1,c); dfs(r,c+1); dfs(r,c-1);
  };
  for (let r = 0; r < m; r++) { dfs(r,0); dfs(r,n-1); }
  for (let c = 0; c < n; c++) { dfs(0,c); dfs(m-1,c); }
  for (let r = 0; r < m; r++) for (let c = 0; c < n; c++)
    board[r][c] = board[r][c] === 'S' ? 'O' : 'X'; // restore safe, capture the rest
}
```

#### 🧪 Walkthrough
Border-connected O's marked 'S' survive; all other O's become X.

#### 🔁 Variations & Follow-ups
- Same "process from the boundary inward" idea as Pacific Atlantic.

---

### 6. Rotting Oranges
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 994

#### 📋 Problem Statement
Each minute, rotten oranges (2) rot adjacent fresh ones (1). Minutes until none fresh, or -1.

#### 🔍 Pattern Recognition
- "simultaneous spread from multiple sources" → **multi-source BFS**.

#### ⚡ Optimized Approach
**Complexity:** Time O(m·n), Space O(m·n).
```javascript
function solveOptimal(grid) {
  const m = grid.length, n = grid[0].length;
  const q = []; let fresh = 0;
  for (let r = 0; r < m; r++) for (let c = 0; c < n; c++) {
    if (grid[r][c] === 2) q.push([r, c]);
    else if (grid[r][c] === 1) fresh++;
  }
  let minutes = 0;
  const dirs = [[1,0],[-1,0],[0,1],[0,-1]];
  while (q.length && fresh > 0) {
    const size = q.length;
    for (let i = 0; i < size; i++) {
      const [r, c] = q.shift();
      for (const [dr, dc] of dirs) {
        const nr = r + dr, nc = c + dc;
        if (nr >= 0 && nc >= 0 && nr < m && nc < n && grid[nr][nc] === 1) {
          grid[nr][nc] = 2; fresh--; q.push([nr, nc]);
        }
      }
    }
    minutes++;
  }
  return fresh === 0 ? minutes : -1;
}
```

#### 🧪 Walkthrough
All initial rotten oranges seed the queue; each BFS level = one minute.

#### 🔁 Variations & Follow-ups
- Walls and Gates (problem 7) is the same multi-source BFS.

---

### 7. Walls and Gates
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 286

#### 📋 Problem Statement
Fill each empty room (INF) with the distance to its nearest gate (0); walls are -1.

#### 🔍 Pattern Recognition
- "distance to nearest source" → **multi-source BFS** from all gates at once.

#### ⚡ Optimized Approach
**Complexity:** Time O(m·n), Space O(m·n).
```javascript
function solveOptimal(rooms) {
  const m = rooms.length, n = rooms[0].length, INF = 2147483647;
  const q = [];
  for (let r = 0; r < m; r++) for (let c = 0; c < n; c++) if (rooms[r][c] === 0) q.push([r, c]);
  const dirs = [[1,0],[-1,0],[0,1],[0,-1]];
  while (q.length) {
    const [r, c] = q.shift();
    for (const [dr, dc] of dirs) {
      const nr = r + dr, nc = c + dc;
      if (nr >= 0 && nc >= 0 && nr < m && nc < n && rooms[nr][nc] === INF) {
        rooms[nr][nc] = rooms[r][c] + 1;
        q.push([nr, nc]);
      }
    }
  }
}
```

#### 🧪 Walkthrough
Starting from all gates, BFS assigns the shortest gate distance to each room.

#### 🔁 Variations & Follow-ups
- 01 Matrix (LC 542) is the identical pattern.

---

### 8. Course Schedule
**Difficulty:** Medium · **Asked at:** Amazon, Meta, Google · **LeetCode #:** 207

#### 📋 Problem Statement
Can all courses be finished given prerequisite pairs (i.e., is the dependency graph acyclic)?

#### 🔍 Pattern Recognition
- "can finish with prerequisites" → **cycle detection in a directed graph** (topo sort feasibility).

#### ⚡ Optimized Approach (Kahn's)
**Complexity:** Time O(V+E), Space O(V+E).
```javascript
function solveOptimal(numCourses, prerequisites) {
  const adj = Array.from({ length: numCourses }, () => []);
  const indeg = new Array(numCourses).fill(0);
  for (const [course, pre] of prerequisites) { adj[pre].push(course); indeg[course]++; }
  const q = [];
  for (let i = 0; i < numCourses; i++) if (indeg[i] === 0) q.push(i);
  let done = 0;
  while (q.length) {
    const node = q.shift(); done++;
    for (const next of adj[node]) if (--indeg[next] === 0) q.push(next);
  }
  return done === numCourses;       // all processed → no cycle
}
```

#### 🧪 Walkthrough
A cycle means some nodes never reach in-degree 0 → `done < numCourses` → false.

#### 🔁 Variations & Follow-ups
- Return the order → Course Schedule II.

---

### 9. Course Schedule II
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 210

#### 📋 Problem Statement
Return a valid order to take all courses, or `[]` if impossible.

#### 🔍 Pattern Recognition
- "valid ordering of dependencies" → **topological sort** (output the Kahn order).

#### ⚡ Optimized Approach
**Complexity:** Time O(V+E), Space O(V+E).
```javascript
function solveOptimal(numCourses, prerequisites) {
  const adj = Array.from({ length: numCourses }, () => []);
  const indeg = new Array(numCourses).fill(0);
  for (const [c, p] of prerequisites) { adj[p].push(c); indeg[c]++; }
  const q = [], order = [];
  for (let i = 0; i < numCourses; i++) if (indeg[i] === 0) q.push(i);
  while (q.length) {
    const node = q.shift(); order.push(node);
    for (const next of adj[node]) if (--indeg[next] === 0) q.push(next);
  }
  return order.length === numCourses ? order : [];
}
```

#### 🧪 Walkthrough
`numCourses=4, prereqs=[[1,0],[2,0],[3,1],[3,2]]` → e.g. `[0,1,2,3]`.

#### 🔁 Variations & Follow-ups
- DFS post-order (reverse) is the alternative topo sort.

---

### 10. Redundant Connection
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 684

#### 📋 Problem Statement
A tree had one extra edge added (forming one cycle). Return the edge that, if removed, restores a tree (the last such edge in input).

#### 🔍 Pattern Recognition
- "find the edge creating a cycle in an undirected graph" → **Union-Find**; the first union that fails is the redundant edge.

#### ⚡ Optimized Approach
**Complexity:** Time O(E·α(V)), Space O(V).
```javascript
function solveOptimal(edges) {
  const parent = [...Array(edges.length + 1).keys()];
  const find = (x) => { while (parent[x] !== x) { parent[x] = parent[parent[x]]; x = parent[x]; } return x; };
  for (const [a, b] of edges) {
    const ra = find(a), rb = find(b);
    if (ra === rb) return [a, b];   // already connected → this edge closes a cycle
    parent[ra] = rb;
  }
  return [];
}
```

#### 🧪 Walkthrough
`[[1,2],[1,3],[2,3]]` → union 1-2, 1-3; edge 2-3 connects already-joined nodes → `[2,3]`.

#### 🔁 Variations & Follow-ups
- Redundant Connection II (directed) is trickier (in-degree + cycle cases).

---

### 11. Number of Connected Components in an Undirected Graph
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 323

#### 📋 Problem Statement
Count connected components given n nodes and edges.

#### 🔍 Pattern Recognition
- "count components" → **Union-Find** (n minus successful unions) or DFS from each unvisited node.

#### ⚡ Optimized Approach
**Complexity:** Time O(V + E·α), Space O(V).
```javascript
function solveOptimal(n, edges) {
  const parent = [...Array(n).keys()];
  const find = (x) => { while (parent[x] !== x) { parent[x] = parent[parent[x]]; x = parent[x]; } return x; };
  let components = n;
  for (const [a, b] of edges) {
    const ra = find(a), rb = find(b);
    if (ra !== rb) { parent[ra] = rb; components--; } // each real union merges two components
  }
  return components;
}
```

#### 🧪 Walkthrough
`n=5, edges=[[0,1],[1,2],[3,4]]` → 5 − 3 unions = **2** components.

#### 🔁 Variations & Follow-ups
- DFS/BFS counting unvisited starts is equivalent.

---

### 12. Graph Valid Tree
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 261

#### 📋 Problem Statement
Do n nodes and edges form a valid tree (connected + acyclic)?

#### 🔍 Pattern Recognition
- "valid tree" → exactly `n-1` edges **and** no cycle (all unions succeed) → **Union-Find**.

#### ⚡ Optimized Approach
**Complexity:** Time O(E·α), Space O(V).
```javascript
function solveOptimal(n, edges) {
  if (edges.length !== n - 1) return false;   // tree must have exactly n-1 edges
  const parent = [...Array(n).keys()];
  const find = (x) => { while (parent[x] !== x) { parent[x] = parent[parent[x]]; x = parent[x]; } return x; };
  for (const [a, b] of edges) {
    const ra = find(a), rb = find(b);
    if (ra === rb) return false;              // cycle
    parent[ra] = rb;
  }
  return true;                                 // n-1 edges + no cycle → connected tree
}
```

#### 🧪 Walkthrough
`n=5, edges=[[0,1],[0,2],[0,3],[1,4]]` → 4 edges, no cycle → true.

#### 🔁 Variations & Follow-ups
- The `n-1` edge check + acyclic ⇒ connected (a nice invariant).

---

### 13. Word Ladder
**Difficulty:** Hard · **Asked at:** Amazon, Meta, Google · **LeetCode #:** 127

#### 📋 Problem Statement
Shortest transformation length from `beginWord` to `endWord`, changing one letter at a time, each intermediate in `wordList`.

#### 🔍 Pattern Recognition
- "shortest transformation, one change at a time" → **BFS** over a graph where edges connect words differing by one letter.

#### ⚡ Optimized Approach
**Complexity:** Time O(N·L·26), Space O(N·L).
```javascript
function solveOptimal(beginWord, endWord, wordList) {
  const words = new Set(wordList);
  if (!words.has(endWord)) return 0;
  let q = [beginWord], steps = 1;
  while (q.length) {
    const next = [];
    for (const word of q) {
      if (word === endWord) return steps;
      for (let i = 0; i < word.length; i++) {
        for (let c = 97; c <= 122; c++) {                 // try each letter a-z
          const cand = word.slice(0, i) + String.fromCharCode(c) + word.slice(i + 1);
          if (words.has(cand)) { words.delete(cand); next.push(cand); } // delete = mark visited
        }
      }
    }
    q = next; steps++;
  }
  return 0;
}
```

#### 🧪 Walkthrough
`"hit"→"cog"` via hit→hot→dot→dog→cog → length **5**.

#### 🔁 Variations & Follow-ups
- Bidirectional BFS roughly halves the work; Word Ladder II returns all shortest paths.

---

### 14. Alien Dictionary
**Difficulty:** Hard · **Asked at:** Amazon, Meta, Google · **LeetCode #:** 269

#### 📋 Problem Statement
Given words sorted in an alien language, derive a valid character order (or "" if invalid).

#### 🔍 Pattern Recognition
- "derive ordering from sorted constraints" → build a graph of char precedence, **topological sort**.

#### ⚡ Optimized Approach
**Complexity:** Time O(total chars), Space O(unique chars).
```javascript
function solveOptimal(words) {
  const adj = new Map(), indeg = new Map();
  for (const w of words) for (const ch of w) { adj.set(ch, adj.get(ch) || new Set()); indeg.set(ch, 0); }
  for (let i = 0; i < words.length - 1; i++) {
    const a = words[i], b = words[i + 1];
    const min = Math.min(a.length, b.length);
    if (a.length > b.length && a.slice(0, min) === b.slice(0, min)) return ""; // invalid prefix
    for (let j = 0; j < min; j++) {
      if (a[j] !== b[j]) {                       // first differing char gives an edge a[j] → b[j]
        if (!adj.get(a[j]).has(b[j])) { adj.get(a[j]).add(b[j]); indeg.set(b[j], indeg.get(b[j]) + 1); }
        break;
      }
    }
  }
  const q = [...indeg.keys()].filter(c => indeg.get(c) === 0);
  let order = "";
  while (q.length) {
    const c = q.shift(); order += c;
    for (const next of adj.get(c)) if (indeg.set(next, indeg.get(next) - 1).get(next) === 0) q.push(next);
  }
  return order.length === indeg.size ? order : ""; // cycle → invalid
}
```

#### 🧪 Walkthrough
`["wrt","wrf","er","ett","rftt"]` → derives an order like "wertf".

#### 🔁 Variations & Follow-ups
- Watch the invalid prefix case ("abc" before "ab").

---

### 15. Swim in Rising Water
**Difficulty:** Hard · **Asked at:** Google · **LeetCode #:** 778

#### 📋 Problem Statement
Grid of elevations; at time t, water level is t. Minimum time to swim from top-left to bottom-right (move to adjacent cells once both ≤ t).

#### 🔍 Pattern Recognition
- "minimize the maximum elevation along a path" → **Dijkstra-like** (min-heap by max-elevation-so-far), or binary search + BFS.

#### ⚡ Optimized Approach (min-heap / modified Dijkstra)
**Complexity:** Time O(n²·log n), Space O(n²).
```javascript
function solveOptimal(grid) {
  const n = grid.length;
  const heap = new Heap((a, b) => a[0] - b[0]); // [maxElevationOnPath, r, c]
  const seen = new Set(['0,0']);
  heap.push([grid[0][0], 0, 0]);
  const dirs = [[1,0],[-1,0],[0,1],[0,-1]];
  while (heap.size()) {
    const [t, r, c] = heap.pop();
    if (r === n - 1 && c === n - 1) return t;   // reached the end; t = answer
    for (const [dr, dc] of dirs) {
      const nr = r + dr, nc = c + dc, key = nr + ',' + nc;
      if (nr >= 0 && nc >= 0 && nr < n && nc < n && !seen.has(key)) {
        seen.add(key);
        heap.push([Math.max(t, grid[nr][nc]), nr, nc]); // path cost = max elevation seen
      }
    }
  }
  return -1;
}
```

#### 🧪 Walkthrough
The heap always expands the path whose max elevation is smallest, so the first time we reach the end gives the minimum required water level.

#### 🔁 Variations & Follow-ups
- Binary search on time + BFS feasibility is an alternative (folder 12).

➡️ Next: [03 · Advanced & Extras](./03-advanced-and-extras.md)
