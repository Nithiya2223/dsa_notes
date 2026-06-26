# Iteration vs Recursion

> They can solve the same problems, but one is often dramatically clearer (or cheaper) than the other. Knowing which to reach for is a quiet signal of seniority in interviews.

---

## 🤔 When Recursion is Natural vs Forced

**Recursion is natural** when the problem has a **self-similar / hierarchical structure** — the
solution for the whole is defined in terms of solutions for smaller, identical-shaped pieces:

- **Trees** — a tree is a root plus left/right subtrees (which are themselves trees).
- **Graphs (DFS)** — explore a node, then recursively explore its neighbors.
- **Divide & conquer** — merge sort, quick sort, binary search.
- **Backtracking** — build a solution by exploring branches and undoing choices.
- **"All combinations / permutations / subsets"** — branch per decision.

Reach for recursion when you catch yourself saying *"to solve this, I first need to solve a
smaller version of the same thing."*

**Recursion is forced** (and you should prefer a loop) when:
- The problem is a **straight linear scan** (sum an array, find a max) — a loop is clearer and uses O(1) stack.
- The recursion would be **very deep and linear** (e.g., a 10⁶-length linked list) — risk of stack overflow.
- You only have **one branch** and no real "combining" step — that's just a disguised loop.

> Heuristic: **branching / hierarchical → recursion. Linear / sequential → iteration.**

---

## 🔄 Converting Between the Two (with examples)

### Example 1 — Linked list length

```javascript
// Recursive
function lengthR(node) {
  if (!node) return 0;              // base case
  return 1 + lengthR(node.next);    // one node + length of the rest
}

// Iterative — preferred here (lists can be long -> avoid stack overflow)
function lengthI(head) {
  let count = 0;
  for (let cur = head; cur !== null; cur = cur.next) count++;
  return count;
}
```
Linear traversal → iteration is clearer and safe for long lists.

### Example 2 — Reverse a linked list

```javascript
// Iterative — O(1) space
function reverseI(head) {
  let prev = null, cur = head;
  while (cur) {
    const next = cur.next; // remember the rest
    cur.next = prev;        // flip the pointer
    prev = cur;             // advance prev
    cur = next;             // advance cur
  }
  return prev;              // new head
}

// Recursive — O(n) stack space
function reverseR(head) {
  if (!head || !head.next) return head;  // base: empty or single node
  const newHead = reverseR(head.next);   // reverse the rest first
  head.next.next = head;                 // make the next node point back to me
  head.next = null;                      // I become the new tail
  return newHead;
}
```
Both are O(n) time. The recursive one is elegant but uses O(n) stack — for a 10⁶ list, prefer iterative.

### Example 3 — Tree traversal (recursion shines)

```javascript
// Recursive in-order — clean and natural
function inorderR(node, out = []) {
  if (!node) return out;
  inorderR(node.left, out);
  out.push(node.val);
  inorderR(node.right, out);
  return out;
}

// Iterative in-order — needs an explicit stack to mimic recursion
function inorderI(root) {
  const out = [], stack = [];
  let cur = root;
  while (cur || stack.length) {
    while (cur) { stack.push(cur); cur = cur.left; } // go all the way left
    cur = stack.pop();                                // visit
    out.push(cur.val);
    cur = cur.right;                                  // then go right
  }
  return out;
}
```
Here recursion is *much* cleaner. The iterative version is only worth it when you fear deep trees
(unbalanced → height up to n → stack overflow) or the interviewer asks for it explicitly.

### General conversion recipe
- **Recursion → iteration:** if linear, use a loop with an accumulator. If branching, use an
  explicit `stack` (DFS) or `queue` (BFS) array and loop until it's empty.
- **Iteration → recursion:** identify the loop variable as the shrinking parameter; the loop body
  becomes the recursive case; the loop's exit condition becomes the base case.

---

## ⚖️ Space Cost: Recursion vs Iteration

This is the crux of the decision in interviews.

| Aspect | Recursion | Iteration |
|--------|-----------|-----------|
| **Extra space** | O(depth) call-stack frames (implicit) | O(1) for the loop itself (explicit data structures extra) |
| **Risk** | Stack overflow if depth is large | None from depth |
| **Readability** | Often clearer for hierarchical problems | Often clearer for linear problems |
| **Speed (constant factor)** | Slight overhead per call (frame setup) | Usually a hair faster |

```
Recursion uses the CALL STACK (implicit, limited):
   sum([1..1e6]) recursively  ->  1,000,000 frames  ->  💥 stack overflow

Iteration uses the HEAP only if you allocate (explicit, large):
   sum([1..1e6]) with a loop   ->  O(1) extra space  ->  ✅ fine
```

**Key insight:** recursion's space cost is *hidden* in the call stack. When you convert to an
iterative solution with an explicit stack/queue, you move that memory from the (small, fixed)
call stack to the (large) heap — which is exactly why iterative DFS survives inputs that crash
recursive DFS.

> Both can be O(n) *time*; the difference is usually **where** the O(n) *space* lives and whether
> you risk overflowing the call stack.

---

## 🧭 Decision Checklist

Ask, in order:

1. **Is the structure hierarchical/branching (tree, graph, divide-and-conquer, backtracking)?**
   → Recursion is natural. Use it unless depth is dangerous.
2. **Could the recursion depth approach the input size (long list, skewed tree, n ≥ ~10⁴)?**
   → Prefer iteration or an explicit-stack version to avoid overflow.
3. **Is it a simple linear scan/accumulation?**
   → Use a loop; recursion adds risk and overhead for no clarity gain.
4. **Did the interviewer ask for O(1) space?**
   → You almost certainly need the iterative version.

---

## ✅ Key Takeaways

1. **Hierarchical/branching problems → recursion; linear scans → iteration.**
2. Any recursion can be made iterative with a loop (linear) or an explicit stack/queue (branching).
3. Recursion's space cost is the **call-stack depth (O(depth))** — invisible but real.
4. Converting to iteration moves that memory to the heap and **eliminates stack-overflow risk**.
5. When the interviewer says **"O(1) space"**, that's your cue to go iterative.

➡️ Next: [07 · How To Think About Problems](./07-how-to-think-about-problems.md) ⭐ (the most important foundation file)
