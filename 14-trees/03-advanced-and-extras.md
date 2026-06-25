# Trees — Advanced Topics & Extras

## 🚀 Advanced Patterns

### 1. "Return value up" vs "carry state down"
The two DFS dialects:
- **Bottom-up (post-order):** the parent combines children's returns (height, diameter, max path sum, balanced).
- **Top-down (pre-order):** pass accumulated state (max-so-far, bounds, path) **down** to children (Count Good Nodes, Validate BST, Path Sum).
Recognizing which you need is the core skill in tree problems.

### 2. Tree DP (post-order DP)
"House Robber III," "Binary Tree Cameras," "Longest Univalue Path" — each node returns a small tuple
of states; the parent combines them. It's DP where the recursion tree *is* the tree (folder 19).

### 3. Lowest Common Ancestor (general tree)
DFS returning the node if it *is* p or q, or where p and q come from different subtrees:
```javascript
function lca(root, p, q) {
  if (!root || root === p || root === q) return root;
  const l = lca(root.left, p, q), r = lca(root.right, p, q);
  if (l && r) return root;     // p and q split here
  return l || r;
}
```

### 4. Morris Traversal (O(1) space)
In-order traversal with no recursion/stack by temporarily threading leaves to their in-order
successor. Niche but impressive when O(1) space is demanded.

### 5. Serialize/deserialize + subtree hashing
Encode subtrees to detect duplicate subtrees (LC 652), or to do O(n+m) subtree matching.

### 6. Path-prefix-sum on trees
"Path Sum III" applies the prefix-sum + hashmap trick along a root-to-node path with backtracking
(folder 07).

---

## 🧠 Edge Cases to Always Check

- **Empty tree** (`root === null`) → 0 / true / [] depending on the problem.
- **Single node** → height 1/depth 0; leaf-specific logic.
- **Skewed tree** (all left or all right) → height O(n); recursion may overflow.
- **Negative values** → max path sum must clamp negative branches; don't assume positives.
- **Duplicate values** → matters for BST validation and subtree matching.
- **One-sided children** → minimum depth must not count a missing side as depth 0.
- **Counting nodes vs edges** for height/depth/diameter — be explicit.

---

## 🔗 Hybrid Problems

1. **Path Sum III** = Trees + Prefix Sum + HashMap (folder 07).
2. **House Robber III** = Trees + DP (post-order states) (folder 19).
3. **Kth Smallest in BST** = Trees + In-order + BST (folder 15).
4. **Serialize/Deserialize** = Trees + String parsing (folder 03).
5. **Vertical Order Traversal** = Trees + BFS + sorting by (col, row).
6. **LCA** = Trees + DFS return-up logic.

---

## 🎯 Google / Meta / Amazon Specific Patterns

- **Google:** Max Path Sum, Serialize/Deserialize, Construct from traversals, LCA in general tree — expects clean recursion and clear "what does each call return."
- **Meta:** Diameter, Right Side View, Level Order, Validate BST, Lowest Common Ancestor — high frequency, fast.
- **Amazon:** Maximum Depth, Balanced Tree, Count Good Nodes, Level Order — bread-and-butter recursion + BFS.

---

## ⏱️ Time Management in Interviews

- **Clarify (1 min):** binary tree or BST? can it be empty? values negative? duplicates allowed?
- **Decide DFS vs BFS:** subtree-dependent answer → DFS; level/nearest → BFS.
- **Decide bottom-up vs top-down:** "what does each recursive call return, and what do I pass down?" — state this out loud.
- **Test:** empty, single node, skewed, negatives.

**Say out loud:** "This is a post-order DFS — each call returns its subtree height, and I update the global diameter as I go."

---

## 📝 Template to Memorize

**DFS (return value up) + BFS (level order):**
```javascript
// Bottom-up DFS skeleton
function dfs(node) {
  if (!node) return /* base value */;
  const l = dfs(node.left);
  const r = dfs(node.right);
  // combine l, r, node.val (update a global if needed)
  return /* value for the parent */;
}

// BFS level-order skeleton
const q = root ? [root] : [];
while (q.length) {
  const size = q.length;
  for (let i = 0; i < size; i++) {
    const node = q.shift();
    // process node
    if (node.left) q.push(node.left);
    if (node.right) q.push(node.right);
  }
}
```

---

## 🔄 Similar Topics — How to Distinguish

| Need | Use | Not | Why |
|------|-----|-----|-----|
| subtree-dependent answer (height, sums) | **DFS (post-order)** | BFS | parent needs children's results |
| level/nearest/min-depth | **BFS** | DFS | explores by distance |
| sorted output / kth in a BST | **in-order DFS** | pre/post | in-order = sorted for BST |
| pass constraint to descendants | **top-down DFS** | bottom-up | state flows down |
| very deep/skewed tree | **iterative DFS** | recursion | avoid stack overflow |
| graph with cycles | ❌ tree recursion | **graph DFS/BFS + visited** | trees have no cycles |

> Rule: **subtree-dependent → bottom-up DFS; level/nearest → BFS; ordered → in-order; constraints flowing down → top-down DFS; deep trees → iterate.**

➡️ Next module: [15 · Binary Search Trees](../15-binary-search-trees/01-concepts-and-patterns.md)
