# Binary Search Trees — Interview Questions

> All problems use `class TreeNode { constructor(val=0,left=null,right=null){...} }`.

## 📊 Problem Difficulty Map

| # | Problem | Difficulty | Companies | Pattern Used |
|---|---------|------------|-----------|--------------|
| 1 | Search in a BST | Easy | Amazon, Google | Ordered descent |
| 2 | Insert into a BST | Medium | Amazon, Microsoft | Ordered descent |
| 3 | Delete Node in a BST | Medium | Amazon, Microsoft | 3-case delete |
| 4 | Validate Binary Search Tree | Medium | Amazon, Meta, Google | Bounds DFS |
| 5 | Kth Smallest Element in a BST | Medium | Amazon, Google | In-order |
| 6 | Binary Search Tree Iterator | Medium | Amazon, Meta | Controlled in-order |
| 7 | Recover Binary Search Tree | Hard | Amazon, Microsoft | In-order swap detection |
| 8 | Closest Binary Search Tree Value | Easy | Google, Microsoft | Ordered descent + track |

---

## Problems

---

### 1. Search in a BST
**Difficulty:** Easy · **Asked at:** Amazon, Google · **LeetCode #:** 700

#### 📋 Problem Statement
Return the subtree rooted at the node equal to `val`, or null.

#### 🔍 Pattern Recognition
- "search in BST" → compare and descend one side.

#### ⚡ Optimized Approach
**Complexity:** Time O(h), Space O(1).
```javascript
function solveOptimal(root, val) {
  let node = root;
  while (node && node.val !== val) node = val < node.val ? node.left : node.right;
  return node;
}
```

#### 🧪 Walkthrough
BST root 4, val 2 → go left → found node 2.

#### 🔁 Variations & Follow-ups
- Recursive form is equally clean.

---

### 2. Insert into a BST
**Difficulty:** Medium · **Asked at:** Amazon, Microsoft · **LeetCode #:** 701

#### 📋 Problem Statement
Insert a value, returning the root (any valid BST is accepted).

#### 🔍 Pattern Recognition
- "insert into BST" → descend to the correct null spot, attach.

#### ⚡ Optimized Approach
**Complexity:** Time O(h), Space O(h).
```javascript
function solveOptimal(root, val) {
  if (!root) return new TreeNode(val);
  if (val < root.val) root.left = solveOptimal(root.left, val);
  else root.right = solveOptimal(root.right, val);
  return root;
}
```

#### 🧪 Walkthrough
Insert 5 into `[4,2,7,1,3]` → goes right of 4, left of 7.

#### 🔁 Variations & Follow-ups
- Iterative insert avoids recursion stack.

---

### 3. Delete Node in a BST
**Difficulty:** Medium · **Asked at:** Amazon, Microsoft · **LeetCode #:** 450

#### 📋 Problem Statement
Delete `key` and return the new root.

#### 🔍 Pattern Recognition
- "delete from BST" → find it, then handle **0/1/2 children**.

#### ⚡ Optimized Approach
**Key Insight:** two-children case → replace with the in-order successor (smallest in the right subtree), then delete that successor.
**Complexity:** Time O(h), Space O(h).
```javascript
function solveOptimal(root, key) {
  if (!root) return null;
  if (key < root.val) root.left = solveOptimal(root.left, key);
  else if (key > root.val) root.right = solveOptimal(root.right, key);
  else {
    if (!root.left) return root.right;
    if (!root.right) return root.left;
    let succ = root.right; while (succ.left) succ = succ.left; // min of right subtree
    root.val = succ.val;
    root.right = solveOptimal(root.right, succ.val);
  }
  return root;
}
```

#### 🧪 Walkthrough
Delete 3 from `[5,3,6,2,4,null,7]` → replace 3 with successor 4.

#### 🔁 Variations & Follow-ups
- Predecessor (max of left subtree) works symmetrically.

---

### 4. Validate Binary Search Tree
**Difficulty:** Medium · **Asked at:** Amazon, Meta, Google · **LeetCode #:** 98

#### 📋 Problem Statement
Is the tree a valid BST?

#### 🔍 Pattern Recognition
- "validate BST" → **bounds DFS** (every node within an open (lo, hi) interval).

#### ⚡ Optimized Approach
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
`[5,1,4,null,null,3,6]` → 3 is in 5's right subtree but < 5 → false.

#### 🔁 Variations & Follow-ups
- In-order traversal must be strictly increasing (track previous value).

---

### 5. Kth Smallest Element in a BST
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 230

#### 📋 Problem Statement
Return the kth smallest value.

#### 🔍 Pattern Recognition
- "kth smallest in BST" → iterative **in-order**, stop at the kth pop.

#### ⚡ Optimized Approach
**Complexity:** Time O(h + k), Space O(h).
```javascript
function solveOptimal(root, k) {
  const stack = []; let node = root;
  while (node || stack.length) {
    while (node) { stack.push(node); node = node.left; }
    node = stack.pop();
    if (--k === 0) return node.val;
    node = node.right;
  }
  return -1;
}
```

#### 🧪 Walkthrough
In-order visits ascending; the kth popped node is the answer.

#### 🔁 Variations & Follow-ups
- Many queries / frequent modifications → augment nodes with subtree sizes.

---

### 6. Binary Search Tree Iterator
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 173

#### 📋 Problem Statement
Implement `next()` (next smallest) and `hasNext()` with O(h) memory and amortized O(1) `next`.

#### 🔍 Pattern Recognition
- "iterate BST in sorted order on demand" → **controlled in-order** using a stack of left-spine nodes.

#### ⚡ Optimized Approach
**Complexity:** `next` amortized O(1), Space O(h).
```javascript
class BSTIterator {
  constructor(root) { this.stack = []; this._pushLeft(root); }
  _pushLeft(node) { while (node) { this.stack.push(node); node = node.left; } }
  next() {
    const node = this.stack.pop();
    this._pushLeft(node.right);   // descend into the right subtree's left spine
    return node.val;
  }
  hasNext() { return this.stack.length > 0; }
}
```

#### 🧪 Walkthrough
Stack holds the path to the smallest unvisited node; `next` pops and primes the right subtree.

#### 🔁 Variations & Follow-ups
- Reverse iterator (largest first): mirror with the right spine.

---

### 7. Recover Binary Search Tree
**Difficulty:** Hard · **Asked at:** Amazon, Microsoft · **LeetCode #:** 99

#### 📋 Problem Statement
Exactly two nodes were swapped by mistake; restore the BST without changing its structure.

#### 🔍 Pattern Recognition
- "two nodes swapped in a BST" → **in-order** should be sorted; find the two violations.

#### ⚡ Optimized Approach
**Key Insight:** in-order, a swap creates one or two descents (`prev > cur`). The first violation's `prev` and the last violation's `cur` are the swapped nodes.
**Complexity:** Time O(n), Space O(h).
```javascript
function solveOptimal(root) {
  let first = null, second = null, prev = null;
  const inorder = (node) => {
    if (!node) return;
    inorder(node.left);
    if (prev && prev.val > node.val) {        // a descent → violation
      if (!first) first = prev;               // first wrong: the larger 'prev'
      second = node;                          // last wrong: the smaller 'cur'
    }
    prev = node;
    inorder(node.right);
  };
  inorder(root);
  [first.val, second.val] = [second.val, first.val]; // swap back
}
```

#### 🧪 Walkthrough
`[3,1,4,null,null,2]` (2 and 3 swapped) → in-order finds them → swap values back.

#### 🔁 Variations & Follow-ups
- Morris traversal achieves O(1) space.

---

### 8. Closest Binary Search Tree Value
**Difficulty:** Easy · **Asked at:** Google, Microsoft · **LeetCode #:** 270

#### 📋 Problem Statement
Return the BST value closest to a target `double`.

#### 🔍 Pattern Recognition
- "closest value" → descend, **track the closest** seen, move toward the target.

#### ⚡ Optimized Approach
**Complexity:** Time O(h), Space O(1).
```javascript
function solveOptimal(root, target) {
  let closest = root.val, node = root;
  while (node) {
    if (Math.abs(node.val - target) < Math.abs(closest - target)) closest = node.val;
    node = target < node.val ? node.left : node.right; // move toward target
  }
  return closest;
}
```

#### 🧪 Walkthrough
BST root 4, target 3.7 → descend, closest converges to 4 (or 3 depending on tree).

#### 🔁 Variations & Follow-ups
- Closest K values (LC 272): in-order + a sliding window / two stacks.

➡️ Next: [03 · Advanced & Extras](./03-advanced-and-extras.md)
