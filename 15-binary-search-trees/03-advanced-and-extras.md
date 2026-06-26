# Binary Search Trees — Advanced Topics & Extras

## 🚀 Advanced Patterns

### 1. Self-balancing BSTs (AVL, Red-Black)
Plain BSTs degrade to O(n) on sorted input. **AVL** trees keep subtree heights within 1 via
rotations; **red-black** trees relax that for fewer rotations (used in many language libraries). You
rarely implement these in interviews, but know *why* they exist and that they guarantee O(log n).

### 2. In-order as the BST swiss-army knife
Kth smallest/largest, validate, recover (find the two swapped nodes), range sum, BST→sorted list,
two-sum-in-BST, mode — all ride on the fact that **in-order = sorted**.

### 3. Augmented BST (order statistics)
Store subtree sizes in each node to answer "kth smallest" and "rank of x" in O(log n) even with
updates — the idea behind order-statistic trees and Count-of-Smaller-Numbers.

### 4. Build / convert
- Sorted array/list → balanced BST (pick the middle).
- BST → sorted doubly linked list (in-order, relink).
- Trim a BST to a value range (prune subtrees outside [low, high]).

### 5. Range and neighbor queries
Range sum (LC 938), successor/predecessor, closest-K — prune by comparing the current node to the
bounds/target and skipping whole subtrees.

### 6. Two Sum in a BST
Use a BST iterator from both ends (smallest & largest) like two pointers on a sorted array (LC 653).

---

## 🧠 Edge Cases to Always Check

- **Empty tree / single node**.
- **Skewed tree** (sorted insertions) → O(n) height; recursion may overflow.
- **Duplicates** — define a consistent rule; they complicate validation and search.
- **Validation by parent only is wrong** — must use ancestor bounds.
- **Delete two-children case** — the trickiest; use in-order successor/predecessor.
- **Equal values vs strict inequality** in validation (`<=`/`>=` bounds).
- **Integer bounds** — use `-Infinity`/`Infinity` as initial validation bounds.

---

## 🔗 Hybrid Problems

1. **Kth Smallest / Validate / Recover** = BST + In-order traversal (folder 14).
2. **Convert Sorted Array to BST** = BST + Divide & Conquer (folder 13).
3. **Count of Smaller Numbers After Self** = augmented BST or merge sort (folder 07).
4. **Two Sum IV (BST)** = BST + Two Pointers/HashSet (folder 05).
5. **Contains Duplicate III** = balanced BST / ordered set for window range queries.

---

## 🎯 Google / Meta / Amazon Specific Patterns

- **Google:** Recover BST, Validate BST, Closest Value, range queries — careful in-order reasoning and bounds.
- **Meta:** Kth Smallest, BST Iterator, Validate BST — clean iterative in-order.
- **Amazon:** Search/Insert/Delete, Convert Sorted Array to BST — fundamentals with the delete-3-cases gotcha.

---

## ⏱️ Time Management in Interviews

- **Clarify (1 min):** is it guaranteed balanced? duplicates allowed? values range?
- **Lead with the invariant out loud:** "Since it's a BST, in-order gives sorted order, so kth smallest is the kth in-order node."
- **For search/insert/delete**, state O(h) and note it's O(log n) only if balanced.
- **Test:** empty, single node, skewed, delete-with-two-children.

**Say out loud:** "I'll validate using (lo, hi) bounds passed down, not just comparing to immediate children — that's the classic trap."

---

## 📝 Template to Memorize

**Iterative in-order (powers kth smallest, iterator, validate, recover):**
```javascript
const stack = []; let node = root;
while (node || stack.length) {
  while (node) { stack.push(node); node = node.left; } // go all the way left
  node = stack.pop();
  // VISIT node.val here (this is ascending order)
  node = node.right;
}
```

**Ordered descent (search/insert/closest):**
```javascript
let node = root;
while (node) {
  if (target === node.val) break;
  node = target < node.val ? node.left : node.right;
}
```

---

## 🔄 Similar Topics — How to Distinguish

| Need | Use | Not | Why |
|------|-----|-----|-----|
| sorted order from a tree | **BST in-order** | heap | heaps aren't fully sorted |
| min/max only, repeatedly | **heap** | BST | heap peek is O(1) |
| search a value with ordering | **BST descent** / **binary search** | linear scan | O(log n) when balanced |
| guaranteed O(log n) ops | **balanced BST (AVL/RB)** | plain BST | plain BST can skew to O(n) |
| range / kth with updates | **augmented/segment tree** | plain BST | need order statistics |

> Rule: **fully-sorted iteration or ordered search → BST (in-order / descent); just min/max → heap; guaranteed balance → self-balancing tree.**

➡️ Next module: [16 · Heaps & Priority Queues](../16-heaps-and-priority-queues/01-concepts-and-patterns.md)
