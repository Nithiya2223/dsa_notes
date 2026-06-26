# Trees — Concepts & Patterns

## 🧭 What is a Tree?

A **tree** is a hierarchical structure of **nodes**: one **root**, and each node has children, with
**no cycles**. A **binary tree** restricts each node to at most two children (`left`, `right`). Trees
model hierarchy — file systems, org charts, the DOM, parse trees — and are the playground for
recursion.

```javascript
class TreeNode {
  constructor(val = 0, left = null, right = null) {
    this.val = val; this.left = left; this.right = right;
  }
}
//        1
//       / \
//      2   3
//     / \
//    4   5
```

Key terms: **root** (top), **leaf** (no children), **height** (longest root→leaf edge count),
**depth** (edges from root to a node), **subtree** (a node + its descendants).

---

## 🖥️ How it works in memory

Like a linked list, tree nodes are **scattered on the heap**, connected by pointers (`left`/`right`).
You reach any node only by **traversing from the root** — no index math.

```
HEAP (nodes connected by pointers):

  node@A {val:1, left:@B, right:@C}
  node@B {val:2, left:@D, right:@E}
  node@C {val:3, left:null, right:null}
  ...

Traversal uses the CALL STACK (recursion) or an explicit stack/queue.
Recursion depth = tree HEIGHT  ->  O(h) space:
  - balanced tree:  h = log n  ->  O(log n)
  - skewed tree:    h = n      ->  O(n)   (degrades to a linked list!)
```

**Why traversal is O(n) and recursion space is O(h):** every node is visited once (O(n) work), but at
any instant only one root-to-current path is on the stack — its length is the height `h`. A balanced
tree gives O(log n) height (cheap); a skewed tree gives O(n) (risk of stack overflow → use iterative).

---

## ⚙️ Core Operations & Complexity

| Operation | Time | Space | Why |
|-----------|------|-------|-----|
| Traverse (DFS/BFS) | O(n) | O(h) DFS / O(w) BFS | Visit each node once; stack=height, queue=width |
| Search (general tree) | O(n) | O(h) | May visit all nodes (no ordering) |
| Height / depth | O(n) | O(h) | One full traversal |
| Insert/delete (general) | O(n) | O(h) | Find the spot first |
| Search/insert (balanced BST) | O(log n) | O(h) | Ordering halves the search (folder 15) |

> A *balanced* binary tree has height O(log n). The complexity of "tree problems" is dominated by the
> O(n) traversal; the recursion uses O(h) stack.

---

## 🍎 Analogy

A tree is a **company org chart**. The CEO is the root; each manager has reports (children); ICs with
no reports are leaves. To count everyone, you ask each manager to count their own team and report
back up (recursion: each node's answer is built from its children's answers). BFS is like surveying
the company **level by level** (all VPs, then all directors, then all managers…).

---

## 🔍 Pattern Recognition — When to Use This

### Trigger words & phrases
- "**binary tree**", "root", "subtree", "ancestor", "leaf" → tree recursion.
- "**level order** / level by level / by depth" → **BFS** with a queue.
- "**depth / height / diameter / path**" → **DFS** returning a value up the recursion.
- "**validate** / **same** / **mirror**" → compare structure recursively.
- "**lowest common ancestor**" → DFS returning found-nodes up.
- "**serialize / deserialize**" → traversal with markers.
- "**construct** from traversals" → recursive index splitting.

### Problem shape signals
- Input is a `TreeNode` root.
- The answer for a node depends on the answers for its **subtrees** → DFS recursion.
- You need **nearest-by-level** info → BFS.

### Decision flowchart
```mermaid
flowchart TD
    A[Tree problem] --> B{Need level-by-level / shortest depth?}
    B -->|Yes| C[BFS with a queue]
    B -->|No| D{Answer depends on subtree results?}
    D -->|Yes| E[DFS: post-order, return value up]
    D -->|No| F{Need ordered/BST property?}
    F -->|Yes| G[In-order traversal / BST (folder 15)]
    F -->|No| H{Compare two trees / mirror / same?}
    H -->|Yes| I[Parallel DFS on both]
    A --> J{Path-related (sum, max path)?}
    J -->|Yes| K[DFS tracking path state / global max]
```

---

## 🧩 Core Patterns in This Topic

### 1. DFS Traversals (pre / in / post-order)
- **Pre-order** (node, left, right): copy/serialize.
- **In-order** (left, node, right): **sorted order for a BST**.
- **Post-order** (left, right, node): aggregate from children (height, delete).
```javascript
function inorder(node, out = []) {
  if (!node) return out;
  inorder(node.left, out);
  out.push(node.val);
  inorder(node.right, out);
  return out;
}
```

### 2. BFS Level-Order
- **When:** level traversal, right-side view, min depth, by-level aggregates.
```javascript
function levelOrder(root) {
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

### 3. "Return value up" DFS (bottom-up)
- **When:** height, diameter, balanced check, max path sum. Each call returns a value its parent uses.

### 4. Parallel DFS (two trees)
- **When:** same tree, symmetric/mirror, subtree-of-another.

### 5. Path / Global State DFS
- **When:** path sum, max path sum — pass running state down or update a global max.

### 6. Construct / Serialize
- **When:** build from preorder+inorder, serialize/deserialize — split arrays / use null markers.

---

## 🔧 JavaScript Implementation (traversals + height)

```javascript
class TreeNode {
  constructor(val = 0, left = null, right = null) { this.val = val; this.left = left; this.right = right; }
}

// Recursive DFS (pre/in/post differ only by where you "visit")
function preorder(node, out = []) {
  if (!node) return out;
  out.push(node.val);          // visit
  preorder(node.left, out);
  preorder(node.right, out);
  return out;
}

// Iterative DFS with an explicit stack (avoids recursion depth limits)
function preorderIter(root) {
  if (!root) return [];
  const out = [], stack = [root];
  while (stack.length) {
    const node = stack.pop();
    out.push(node.val);
    if (node.right) stack.push(node.right); // push right first → left processed first
    if (node.left) stack.push(node.left);
  }
  return out;
}

// Height (post-order: answer built from children)
function height(node) {
  if (!node) return 0;
  return 1 + Math.max(height(node.left), height(node.right));
}
```

---

## ⚠️ Common Mistakes & Pitfalls

1. **Missing the null base case.** Every recursive tree function must handle `node === null` first,
   or you'll dereference null.

2. **Confusing height vs depth.** Height = longest path *down* to a leaf; depth = distance *down from*
   the root. Off-by-one (counting nodes vs edges) is common — be consistent.

3. **Using recursion on a possibly skewed/deep tree.** Height can be O(n) → stack overflow. Use
   iterative traversal for very deep trees.

4. **Wrong traversal for the goal.** In-order gives sorted output **only for a BST**. Use post-order
   when a node needs its children's results.

5. **BFS without snapshotting `queue.length`** → levels bleed together. Capture the size before the level loop.

6. **Returning the wrong thing in "return value up" DFS.** E.g., diameter: return *height* up, but
   update the *diameter* via a side variable — mixing them is a classic bug.

---

## 🔗 How This Connects to Other Topics

- **Recursion / Backtracking** — DFS is recursion; root-to-leaf paths are backtracking (folder 11).
- **Queues** — BFS engine (folder 10).
- **Stacks** — iterative DFS (folder 09).
- **BST** — ordered binary trees (folder 15).
- **Graphs** — a tree is an acyclic connected graph; DFS/BFS generalize (folder 18).
- **DP on trees** — "house robber III," tree DP via post-order (folder 19).
- **Prefix Sum** — Path Sum III uses prefix sums on a path (folder 07).

---

## 📚 Prerequisites

- [Recursion & the Call Stack](../01-foundations/05-recursion-and-call-stack.md) — essential.
- [Queues](../10-queues/01-concepts-and-patterns.md) and [Stacks](../09-stacks/01-concepts-and-patterns.md) — for BFS/iterative DFS.

➡️ Practice: [02 · Interview Questions](./02-interview-questions.md)
