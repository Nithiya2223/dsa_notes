# Trees — Interview Questions

> All problems use `class TreeNode { constructor(val=0, left=null, right=null){...} }`.

## 📊 Problem Difficulty Map

| # | Problem | Difficulty | Companies | Pattern Used |
|---|---------|------------|-----------|--------------|
| 1 | Invert Binary Tree | Easy | Google, Amazon | DFS swap |
| 2 | Maximum Depth | Easy | Amazon, Meta | DFS height |
| 3 | Diameter of Binary Tree | Easy | Meta, Amazon | DFS return height, global max |
| 4 | Balanced Binary Tree | Easy | Amazon, Meta | DFS height + flag |
| 5 | Same Tree | Easy | Amazon, LinkedIn | Parallel DFS |
| 6 | Subtree of Another Tree | Easy | Amazon, Meta | DFS + sameTree |
| 7 | Lowest Common Ancestor of BST | Medium | Amazon, Meta | BST property |
| 8 | Binary Tree Level Order Traversal | Medium | Amazon, Meta | BFS |
| 9 | Binary Tree Right Side View | Medium | Amazon, Meta | BFS last-of-level |
| 10 | Count Good Nodes | Medium | Amazon, Microsoft | DFS with max-so-far |
| 11 | Validate Binary Search Tree | Medium | Amazon, Meta, Google | DFS with bounds |
| 12 | Kth Smallest in BST | Medium | Amazon, Google | In-order |
| 13 | Construct Tree from Preorder & Inorder | Medium | Amazon, Microsoft | Recursive split |
| 14 | Binary Tree Maximum Path Sum | Hard | Amazon, Meta, Google | DFS gain + global max |
| 15 | Serialize and Deserialize Binary Tree | Hard | Amazon, Meta, Google | Pre-order + markers |

---

## Problems

---

### 1. Invert Binary Tree
**Difficulty:** Easy · **Asked at:** Google, Amazon · **LeetCode #:** 226

#### 📋 Problem Statement
Mirror the tree (swap every node's children).

#### 🔍 Pattern Recognition
- "mirror / swap children" → simple **DFS** swapping left/right.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(h).
```javascript
function solveOptimal(root) {
  if (!root) return null;
  [root.left, root.right] = [solveOptimal(root.right), solveOptimal(root.left)];
  return root;
}
```

#### 🧪 Walkthrough
`[4,2,7,1,3,6,9]` → `[4,7,2,9,6,3,1]`.

#### 🔁 Variations & Follow-ups
- Iterative with a queue/stack also works.

---

### 2. Maximum Depth of Binary Tree
**Difficulty:** Easy · **Asked at:** Amazon, Meta · **LeetCode #:** 104

#### 📋 Problem Statement
Return the maximum depth (root to farthest leaf).

#### 🔍 Pattern Recognition
- "depth/height" → post-order DFS: `1 + max(left, right)`.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(h).
```javascript
function solveOptimal(root) {
  if (!root) return 0;
  return 1 + Math.max(solveOptimal(root.left), solveOptimal(root.right));
}
```

#### 🧪 Walkthrough
`[3,9,20,null,null,15,7]` → depth **3**.

#### 🔁 Variations & Follow-ups
- Minimum Depth (LC 111): careful with one-sided children.

---

### 3. Diameter of Binary Tree
**Difficulty:** Easy · **Asked at:** Meta, Amazon · **LeetCode #:** 543

#### 📋 Problem Statement
Longest path (edges) between any two nodes.

#### 🔍 Pattern Recognition
- "longest path through any node" → DFS that **returns height** but **updates a global diameter**.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(h).
```javascript
function solveOptimal(root) {
  let best = 0;
  const height = (node) => {
    if (!node) return 0;
    const l = height(node.left), r = height(node.right);
    best = Math.max(best, l + r);   // path through this node
    return 1 + Math.max(l, r);      // height returned to parent
  };
  height(root);
  return best;
}
```

#### 🧪 Walkthrough
`[1,2,3,4,5]` → longest path 4→2→1→3 = **3** edges.

#### 🔁 Variations & Follow-ups
- The key trick: return height, but track diameter separately.

---

### 4. Balanced Binary Tree
**Difficulty:** Easy · **Asked at:** Amazon, Meta · **LeetCode #:** 110

#### 📋 Problem Statement
Is the tree height-balanced (subtree heights differ by ≤ 1 everywhere)?

#### 🔍 Pattern Recognition
- "balanced" → DFS returning height, **short-circuit** to -1 on imbalance.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(h).
```javascript
function solveOptimal(root) {
  const dfs = (node) => {
    if (!node) return 0;
    const l = dfs(node.left); if (l === -1) return -1;
    const r = dfs(node.right); if (r === -1) return -1;
    if (Math.abs(l - r) > 1) return -1;     // unbalanced sentinel
    return 1 + Math.max(l, r);
  };
  return dfs(root) !== -1;
}
```

#### 🧪 Walkthrough
A skewed tree returns -1 at the first imbalance → false.

#### 🔁 Variations & Follow-ups
- The -1 sentinel avoids recomputing heights (naive is O(n²)).

---

### 5. Same Tree
**Difficulty:** Easy · **Asked at:** Amazon, LinkedIn · **LeetCode #:** 100

#### 📋 Problem Statement
Are two trees structurally identical with equal values?

#### 🔍 Pattern Recognition
- "compare two trees" → **parallel DFS**.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(h).
```javascript
function solveOptimal(p, q) {
  if (!p && !q) return true;
  if (!p || !q || p.val !== q.val) return false;
  return solveOptimal(p.left, q.left) && solveOptimal(p.right, q.right);
}
```

#### 🧪 Walkthrough
Mismatch in structure or value returns false immediately.

#### 🔁 Variations & Follow-ups
- Symmetric Tree (LC 101): compare left subtree with mirrored right.

---

### 6. Subtree of Another Tree
**Difficulty:** Easy · **Asked at:** Amazon, Meta · **LeetCode #:** 572

#### 📋 Problem Statement
Is `subRoot` a subtree of `root`?

#### 🔍 Pattern Recognition
- "is one tree inside another" → DFS over `root`, test **sameTree** at each node.

#### ⚡ Optimized Approach
**Complexity:** Time O(n·m), Space O(h).
```javascript
function solveOptimal(root, subRoot) {
  const same = (a, b) => {
    if (!a && !b) return true;
    if (!a || !b || a.val !== b.val) return false;
    return same(a.left, b.left) && same(a.right, b.right);
  };
  if (!root) return false;
  if (same(root, subRoot)) return true;
  return solveOptimal(root.left, subRoot) || solveOptimal(root.right, subRoot);
}
```

#### 🧪 Walkthrough
Checks each node of `root` as a potential match for `subRoot`.

#### 🔁 Variations & Follow-ups
- O(n+m) via serialization + KMP substring match.

---

### 7. Lowest Common Ancestor of a BST
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 235

#### 📋 Problem Statement
LCA of two nodes in a BST.

#### 🔍 Pattern Recognition
- "LCA in a **BST**" → use the **ordering**: the split point where p and q go different directions.

#### ⚡ Optimized Approach
**Complexity:** Time O(h), Space O(1).
```javascript
function solveOptimal(root, p, q) {
  let node = root;
  while (node) {
    if (p.val < node.val && q.val < node.val) node = node.left;       // both left
    else if (p.val > node.val && q.val > node.val) node = node.right; // both right
    else return node;                                                  // split → LCA
  }
  return null;
}
```

#### 🧪 Walkthrough
BST root 6, p=2, q=8 → they split at 6 → LCA **6**.

#### 🔁 Variations & Follow-ups
- LCA in a general binary tree (LC 236): DFS returning found nodes up.

---

### 8. Binary Tree Level Order Traversal
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 102

#### 📋 Problem Statement
Return node values grouped by level.

#### 🔍 Pattern Recognition
- "level by level" → **BFS** snapshotting level size.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(w).
```javascript
function solveOptimal(root) {
  if (!root) return [];
  const res = [], q = [root];
  while (q.length) {
    const level = [], size = q.length;
    for (let i = 0; i < size; i++) {
      const node = q.shift();
      level.push(node.val);
      if (node.left) q.push(node.left);
      if (node.right) q.push(node.right);
    }
    res.push(level);
  }
  return res;
}
```

#### 🧪 Walkthrough
`[3,9,20,null,null,15,7]` → `[[3],[9,20],[15,7]]`.

#### 🔁 Variations & Follow-ups
- Zigzag order (LC 103): reverse alternate levels.

---

### 9. Binary Tree Right Side View
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 199

#### 📋 Problem Statement
Values visible from the right (last node of each level).

#### 🔍 Pattern Recognition
- "right side view" → BFS, take the **last node** of each level.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(w).
```javascript
function solveOptimal(root) {
  if (!root) return [];
  const res = [], q = [root];
  while (q.length) {
    const size = q.length;
    for (let i = 0; i < size; i++) {
      const node = q.shift();
      if (i === size - 1) res.push(node.val);   // last in level = rightmost
      if (node.left) q.push(node.left);
      if (node.right) q.push(node.right);
    }
  }
  return res;
}
```

#### 🧪 Walkthrough
`[1,2,3,null,5,null,4]` → `[1,3,4]`.

#### 🔁 Variations & Follow-ups
- Left side view: take the first of each level.

---

### 10. Count Good Nodes in Binary Tree
**Difficulty:** Medium · **Asked at:** Amazon, Microsoft · **LeetCode #:** 1448

#### 📋 Problem Statement
A node is "good" if no node on the path from root to it has a greater value. Count good nodes.

#### 🔍 Pattern Recognition
- "compare to max on the path" → DFS carrying **max-so-far** down.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(h).
```javascript
function solveOptimal(root) {
  const dfs = (node, maxSoFar) => {
    if (!node) return 0;
    let count = node.val >= maxSoFar ? 1 : 0;
    const nextMax = Math.max(maxSoFar, node.val);
    return count + dfs(node.left, nextMax) + dfs(node.right, nextMax);
  };
  return dfs(root, -Infinity);
}
```

#### 🧪 Walkthrough
Root is always good; a child is good iff ≥ all ancestors.

#### 🔁 Variations & Follow-ups
- Carrying state *down* is the complement of returning values *up*.

---

### 11. Validate Binary Search Tree
**Difficulty:** Medium · **Asked at:** Amazon, Meta, Google · **LeetCode #:** 98

#### 📋 Problem Statement
Is the tree a valid BST (left subtree < node < right subtree, recursively)?

#### 🔍 Pattern Recognition
- "validate BST" → DFS carrying **(min, max) bounds** down.

#### ⚡ Optimized Approach
**Key Insight:** each node must lie within an open interval narrowed by its ancestors.
**Complexity:** Time O(n), Space O(h).
```javascript
function solveOptimal(root) {
  const dfs = (node, lo, hi) => {
    if (!node) return true;
    if (node.val <= lo || node.val >= hi) return false;
    return dfs(node.left, lo, node.val) && dfs(node.right, node.val, hi);
  };
  return dfs(root, -Infinity, Infinity);
}
```

#### 🧪 Walkthrough
`[5,1,4,null,null,3,6]` → 4 is in right subtree of 5 but < 5 → false.

#### 🔁 Variations & Follow-ups
- In-order traversal must be strictly increasing — an alternative check.

---

### 12. Kth Smallest Element in a BST
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 230

#### 📋 Problem Statement
Return the kth smallest value in a BST.

#### 🔍 Pattern Recognition
- "kth smallest in BST" → **in-order traversal** yields sorted order; stop at k.

#### ⚡ Optimized Approach
**Complexity:** Time O(h + k), Space O(h).
```javascript
function solveOptimal(root, k) {
  const stack = [];
  let node = root;
  while (node || stack.length) {
    while (node) { stack.push(node); node = node.left; } // go far left
    node = stack.pop();
    if (--k === 0) return node.val;                       // kth visited
    node = node.right;
  }
  return -1;
}
```

#### 🧪 Walkthrough
In-order visits ascending; the kth pop is the answer.

#### 🔁 Variations & Follow-ups
- Frequent queries → augment nodes with subtree counts.

---

### 13. Construct Binary Tree from Preorder and Inorder Traversal
**Difficulty:** Medium · **Asked at:** Amazon, Microsoft · **LeetCode #:** 105

#### 📋 Problem Statement
Rebuild the tree from its preorder and inorder arrays.

#### 🔍 Pattern Recognition
- "construct from traversals" → preorder gives the **root**; inorder splits **left/right** subtrees.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(n).
```javascript
function solveOptimal(preorder, inorder) {
  const idx = new Map();
  inorder.forEach((v, i) => idx.set(v, i));   // value → inorder index
  let pre = 0;
  const build = (lo, hi) => {
    if (lo > hi) return null;
    const rootVal = preorder[pre++];
    const root = new TreeNode(rootVal);
    const mid = idx.get(rootVal);             // split inorder around root
    root.left = build(lo, mid - 1);
    root.right = build(mid + 1, hi);
    return root;
  };
  return build(0, inorder.length - 1);
}
```

#### 🧪 Walkthrough
pre `[3,9,20,15,7]`, in `[9,3,15,20,7]` → root 3, left subtree from 9, right from 15,20,7.

#### 🔁 Variations & Follow-ups
- Construct from inorder + postorder (LC 106): consume postorder from the end.

---

### 14. Binary Tree Maximum Path Sum
**Difficulty:** Hard · **Asked at:** Amazon, Meta, Google · **LeetCode #:** 124

#### 📋 Problem Statement
Maximum sum of any path (any node to any node, at least one node).

#### 🔍 Pattern Recognition
- "max path through any node" → DFS returning the best **downward gain**, updating a **global max** for the bend.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(h).
```javascript
function solveOptimal(root) {
  let best = -Infinity;
  const gain = (node) => {
    if (!node) return 0;
    const l = Math.max(0, gain(node.left));   // ignore negative branches
    const r = Math.max(0, gain(node.right));
    best = Math.max(best, node.val + l + r);  // path bending at this node
    return node.val + Math.max(l, r);         // best single downward path
  };
  gain(root);
  return best;
}
```

#### 🧪 Walkthrough
`[-10,9,20,null,null,15,7]` → best path 15→20→7 = **42**.

#### 🔁 Variations & Follow-ups
- Clamping negatives to 0 is what lets you drop harmful branches.

---

### 15. Serialize and Deserialize Binary Tree
**Difficulty:** Hard · **Asked at:** Amazon, Meta, Google · **LeetCode #:** 297

#### 📋 Problem Statement
Encode a tree to a string and decode it back.

#### 🔍 Pattern Recognition
- "serialize/deserialize" → **pre-order with null markers**; rebuild in the same order.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(n).
```javascript
function serialize(root) {
  const out = [];
  const dfs = (node) => {
    if (!node) { out.push('#'); return; }   // null marker
    out.push(node.val);
    dfs(node.left); dfs(node.right);
  };
  dfs(root);
  return out.join(',');
}
function deserialize(data) {
  const vals = data.split(',');
  let i = 0;
  const build = () => {
    const v = vals[i++];
    if (v === '#') return null;
    const node = new TreeNode(Number(v));
    node.left = build();
    node.right = build();
    return node;
  };
  return build();
}
```

#### 🧪 Walkthrough
`[1,2,3,null,null,4,5]` → `"1,2,#,#,3,4,#,#,5,#,#"` → rebuilt identically.

#### 🔁 Variations & Follow-ups
- BFS/level-order serialization is an alternative (LeetCode's display format).

➡️ Next: [03 · Advanced & Extras](./03-advanced-and-extras.md)
