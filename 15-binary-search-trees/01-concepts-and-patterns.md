# Binary Search Trees — Concepts & Patterns

## 🧭 What is a Binary Search Tree?

A **Binary Search Tree (BST)** is a binary tree with an **ordering invariant**: for every node, all
values in its **left** subtree are **smaller**, and all values in its **right** subtree are **larger**.
This invariant turns search, insert, and delete into "follow one path" operations — **O(h)**, which is
O(log n) when balanced.

```
        8
       / \
      3   10
     / \    \
    1   6    14
       / \   /
      4   7 13

Invariant: left subtree < node < right subtree, recursively.
In-order traversal → 1 3 4 6 7 8 10 13 14  (SORTED!)
```

---

## 🖥️ How it works in memory

Same node-and-pointer layout as any binary tree (scattered on the heap). The magic is the
**ordering**: at each node you compare and go **one** direction, discarding the other subtree — just
like binary search on a sorted array, but on a tree.

```
search(7):
   start at 8: 7 < 8 → go LEFT (discard right subtree of 8)
   at 3:       7 > 3 → go RIGHT
   at 6:       7 > 6 → go RIGHT
   at 7:       found!  (3 comparisons for 9 nodes ≈ log n)
```

**Why O(h):** each comparison halves the candidate set *if the tree is balanced* (h ≈ log n). But a
BST built from sorted insertions degenerates into a **linked list** (h = n) → O(n) operations. That's
why **self-balancing BSTs** (AVL, red-black) exist — they keep h = O(log n) via rotations.

```
Balanced (h ≈ log n):      Degenerate (h = n, from inserting 1,2,3,4,5):
      3                          1
     / \                          \
    2   5                          2
   /   / \                          \
  1   4   6                          3   ← effectively a linked list → O(n)
```

---

## ⚙️ Core Operations & Complexity

| Operation | Balanced | Worst (skewed) | Space | Why |
|-----------|----------|----------------|-------|-----|
| Search | O(log n) | O(n) | O(h) | Follow one path |
| Insert | O(log n) | O(n) | O(h) | Find spot, attach |
| Delete | O(log n) | O(n) | O(h) | Find, then re-link (3 cases) |
| Min / Max | O(log n) | O(n) | O(1) | Leftmost / rightmost |
| In-order (sorted) | O(n) | O(n) | O(h) | Visit all |
| Successor / Predecessor | O(log n) | O(n) | O(h) | Ordering-guided |
| Build balanced from sorted | O(n) | — | O(n) | Pick middle as root recursively |

---

## 🍎 Analogy

A BST is a **"higher or lower" guessing game** built into a structure. Each node asks "is your number
higher or lower than me?" and sends you down exactly one branch — like the dictionary/phone-book
search. As long as the tree is balanced, you home in on any value in ~log n questions. If someone
fed the numbers in already-sorted, the "tree" becomes a single long chain and the game degrades to
asking everyone one by one.

---

## 🔍 Pattern Recognition — When to Use This

### Trigger words & phrases
- "**BST**", "binary search tree", "sorted tree" → exploit the ordering.
- "**in-order** traversal" / "kth smallest/largest" → BST in-order = sorted.
- "**search / insert / delete** in a BST" → O(h) path operations.
- "**range** [low, high] in a BST" → prune subtrees outside the range.
- "**validate** BST" → bounds DFS or in-order monotonic check.
- "**closest** value", "successor/predecessor" → ordering-guided descent.
- "convert **sorted array/list** to balanced BST" → pick middle recursively.

### Problem shape signals
- The tree's values are **ordered** and you can decide direction by comparison.
- You want **sorted** processing without sorting (in-order traversal).

### Decision flowchart
```mermaid
flowchart TD
    A[BST problem] --> B{Need sorted order / kth element?}
    B -->|Yes| C[In-order traversal (iterative for kth)]
    B -->|No| D{Search / insert / delete a value?}
    D -->|Yes| E[Compare & descend one side: O(h)]
    D -->|No| F{Validate it's a BST?}
    F -->|Yes| G[Bounds DFS or in-order monotonic check]
    A --> H{Build/balance from sorted data?}
    H -->|Yes| I[Middle element as root, recurse halves]
    A --> J{Range / closest / successor?}
    J -->|Yes| K[Prune by comparing to low/high/target]
```

---

## 🧩 Core Patterns in This Topic

### 1. Ordered Descent (search/insert)
- **When:** find/insert a value. Compare and go left or right.
```javascript
function search(root, target) {
  let node = root;
  while (node) {
    if (target === node.val) return node;
    node = target < node.val ? node.left : node.right;
  }
  return null;
}
```

### 2. In-order = Sorted
- **When:** kth smallest, validate, range sum, two-sum in BST.
- In-order yields ascending values; track a running count/previous.

### 3. Bounds-DFS Validation
- **When:** validate BST. Pass (lo, hi) bounds down (folder 14, problem 11).

### 4. Delete (three cases)
- **When:** remove a node. Cases: leaf → null; one child → that child; two children → replace with in-order successor.

### 5. Build Balanced from Sorted
- **When:** "sorted array → BST." Middle = root → recurse on halves → O(log n) height.

### 6. Successor / Predecessor / Closest
- **When:** "next larger," "closest value." Track candidate while descending.

---

## 🔧 JavaScript Implementation (search / insert / delete)

```javascript
class TreeNode {
  constructor(val = 0, left = null, right = null) { this.val = val; this.left = left; this.right = right; }
}

function insert(root, val) {
  if (!root) return new TreeNode(val);
  if (val < root.val) root.left = insert(root.left, val);
  else root.right = insert(root.right, val);
  return root;
}

function findMin(node) {            // leftmost node = smallest
  while (node.left) node = node.left;
  return node;
}

function deleteNode(root, key) {
  if (!root) return null;
  if (key < root.val) root.left = deleteNode(root.left, key);
  else if (key > root.val) root.right = deleteNode(root.right, key);
  else {
    // found the node to delete — 3 cases
    if (!root.left) return root.right;             // no left child
    if (!root.right) return root.left;             // no right child
    const successor = findMin(root.right);         // in-order successor
    root.val = successor.val;                       // copy value
    root.right = deleteNode(root.right, successor.val); // delete the successor
  }
  return root;
}

// In-order traversal (sorted output)
function inorder(node, out = []) {
  if (!node) return out;
  inorder(node.left, out);
  out.push(node.val);
  inorder(node.right, out);
  return out;
}

// Sorted array → height-balanced BST
function sortedArrayToBST(nums) {
  const build = (lo, hi) => {
    if (lo > hi) return null;
    const mid = (lo + hi) >> 1;                     // middle as root keeps it balanced
    const node = new TreeNode(nums[mid]);
    node.left = build(lo, mid - 1);
    node.right = build(mid + 1, hi);
    return node;
  };
  return build(0, nums.length - 1);
}
```

---

## ⚠️ Common Mistakes & Pitfalls

1. **Validating with only immediate children.** A node can be > its parent but still violate an
   *ancestor's* bound. Use **(lo, hi) bounds** propagated down, not just `left.val < node.val < right.val`.

2. **Assuming the BST is balanced.** Without balancing, operations are O(n). Mention this; for guaranteed O(log n) you'd need an AVL/red-black tree.

3. **Delete bugs.** The two-children case is the tricky one — replace with the in-order successor (or predecessor) and delete that node.

4. **In-order recursion overflow** on a skewed BST (height O(n)) → use iterative in-order for very large trees.

5. **Off-by-one in kth smallest.** Decrement `k` when you *visit* (pop) a node in-order; return when it hits 0.

6. **Duplicates.** Decide a consistent rule (e.g., duplicates go right) or the invariant breaks.

---

## 🔗 How This Connects to Other Topics

- **Trees** — a BST is a binary tree with an invariant (folder 14).
- **Binary Search** — a BST *is* binary search on a tree structure (folder 12).
- **Sorting** — in-order traversal yields sorted output; sorted input builds a balanced BST (folder 13).
- **Heaps** — both are trees but heaps order by priority, not by total ordering (folder 16).
- **Self-balancing trees** — AVL/red-black guarantee O(log n) (advanced).

---

## 📚 Prerequisites

- [Trees — Concepts](../14-trees/01-concepts-and-patterns.md) — traversals and recursion.
- [Binary Search](../12-binary-search/01-concepts-and-patterns.md) — the same halving idea.

➡️ Practice: [02 · Interview Questions](./02-interview-questions.md)
