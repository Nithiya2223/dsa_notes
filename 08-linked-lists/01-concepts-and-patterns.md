# Linked Lists — Concepts & Patterns

## 🧭 What is a Linked List?

A **linked list** is a linear collection of **nodes**, where each node holds a **value** and a
**pointer (reference)** to the next node. Unlike arrays, the nodes are **not** stored contiguously —
they're scattered in memory and chained together by pointers. This trades fast random access for
fast insertion/deletion.

```javascript
class ListNode {
  constructor(val = 0, next = null) {
    this.val = val;   // the data
    this.next = next; // reference to the next node (null = end)
  }
}
// 1 -> 2 -> 3 -> null
const head = new ListNode(1, new ListNode(2, new ListNode(3)));
```

Variants: **singly** (next only), **doubly** (next + prev), **circular** (tail points back to head).

---

## 🖥️ How it works in memory

Array elements are adjacent (index math → O(1) access). Linked-list nodes live **anywhere** on the
heap; you reach node *k* only by **following pointers** from the head — O(n).

```
ARRAY (contiguous):           LINKED LIST (scattered, chained):
 addr 1000 1004 1008           node@7000        node@2200        node@9100
 +----+----+----+             +-----+------+   +-----+------+   +-----+------+
 | 10 | 20 | 30 |             | 10  | 2200 |-> | 20  | 9100 |-> | 30  | null |
 +----+----+----+             +-----+------+   +-----+------+   +-----+------+
 arr[2] = base+2*size           val   next       val   next       val   next
   -> O(1)                    reach 3rd node = follow 2 pointers -> O(n)
```

**Why insert/delete is O(1) (given the node):** you only rewire a couple of pointers — no shifting
of other elements (unlike arrays). **Why access/search is O(n):** there's no address arithmetic; you
must walk the chain. The cost of that flexibility is an extra pointer's worth of memory per node and
poor cache locality.

---

## ⚙️ Core Operations & Complexity

| Operation | Time | Space | Why |
|-----------|------|-------|-----|
| Access k-th node | O(n) | O(1) | Must follow pointers from head |
| Search by value | O(n) | O(1) | Scan the chain |
| Insert at head | O(1) | O(1) | New node points to old head |
| Insert/delete after a known node | O(1) | O(1) | Rewire 1–2 pointers |
| Insert/delete at tail (no tail ptr) | O(n) | O(1) | Must walk to the end |
| Insert/delete at tail (with tail ptr) | O(1) | O(1) | Direct |
| Reverse | O(n) | O(1) | One pass rewiring pointers |

---

## 🍎 Analogy

A linked list is a **scavenger hunt**. Each clue (node) tells you where the *next* clue is, but
gives no shortcut to clue #7 — you must follow them in order from the start (O(n) access). However,
inserting a new clue between two existing ones is trivial: just rewrite two "go here next" notes
(O(1) insert), no need to renumber everything like you would with bolted-down lockers (an array).

---

## 🔍 Pattern Recognition — When to Use This

### Trigger words & phrases
- "**reverse** a list / sublist / in groups of k" → pointer reversal.
- "**cycle** / loop detection" → fast & slow pointers (Floyd).
- "**middle** of the list" → fast & slow.
- "**nth node from the end**" → two pointers with a head start.
- "**merge** sorted lists" → two-pointer merge / heap for k lists.
- "**reorder / palindrome** list" → find middle + reverse second half.
- "remove node / dedup" → dummy head + prev pointer.
- "deep copy with random pointers" → hashmap (old→new) or interleaving.

### Problem shape signals
- The input is a `ListNode` head (not an array).
- You're rewiring `.next` pointers, not indexing.
- O(1) space is desired → in-place pointer manipulation rather than copying to an array.

### Decision flowchart
```mermaid
flowchart TD
    A[Linked list problem] --> B{Detect cycle / find middle / nth-from-end?}
    B -->|Yes| C[Fast & Slow pointers]
    B -->|No| D{Reverse all or part?}
    D -->|Yes| E[Iterative pointer reversal: prev/cur/next]
    D -->|No| F{Merge sorted lists?}
    F -->|Two lists| G[Two-pointer merge with dummy head]
    F -->|K lists| H[Min-heap or divide & conquer]
    A --> I{Insert/remove nodes?}
    I -->|Yes| J[Dummy head + prev pointer]
    A --> K{Copy with extra pointers?}
    K -->|Yes| L[HashMap old→new node]
```

---

## 🧩 Core Patterns in This Topic

### 1. Dummy (Sentinel) Head
- **What:** a fake node before the head so head-removal/insertion has no special case.
- **When:** any insert/delete that might touch the head.
- **Template:** `const dummy = new ListNode(0, head); /* ... */ return dummy.next;`

### 2. Iterative Pointer Reversal
- **What:** flip `.next` pointers one by one with `prev/cur/next`.
- **When:** reverse list / sublist / k-groups.
- **Template:**
  ```javascript
  let prev = null, cur = head;
  while (cur) { const next = cur.next; cur.next = prev; prev = cur; cur = next; }
  return prev;
  ```

### 3. Fast & Slow Pointers
- **What:** two pointers at different speeds.
- **When:** cycle detection, middle, nth-from-end, palindrome.
- **Template:** `while (fast && fast.next) { slow = slow.next; fast = fast.next.next; }`

### 4. Two-Pointer Merge
- **What:** weave two sorted lists by advancing the smaller head.
- **When:** Merge Two Sorted Lists; building block of merge sort on lists.

### 5. HashMap Node Mapping
- **What:** map each original node to its copy.
- **When:** deep copy with random/extra pointers.

### 6. Runner with Gap (nth from end)
- **What:** advance one pointer `n` ahead, then move both together.
- **When:** remove/return nth node from the end in one pass.

---

## 🔧 JavaScript Implementation (singly linked list + helpers)

```javascript
class ListNode {
  constructor(val = 0, next = null) { this.val = val; this.next = next; }
}

class LinkedList {
  constructor() { this.head = null; this.size = 0; }

  prepend(val) {                       // O(1)
    this.head = new ListNode(val, this.head);
    this.size++;
  }

  append(val) {                        // O(n) without a tail pointer
    const node = new ListNode(val);
    if (!this.head) { this.head = node; }
    else {
      let cur = this.head;
      while (cur.next) cur = cur.next;  // walk to the tail
      cur.next = node;
    }
    this.size++;
  }

  deleteValue(val) {                   // O(n)
    const dummy = new ListNode(0, this.head); // sentinel handles head deletion
    let prev = dummy;
    while (prev.next) {
      if (prev.next.val === val) { prev.next = prev.next.next; this.size--; break; }
      prev = prev.next;
    }
    this.head = dummy.next;
  }

  reverse() {                          // O(n), O(1)
    let prev = null, cur = this.head;
    while (cur) { const next = cur.next; cur.next = prev; prev = cur; cur = next; }
    this.head = prev;
  }

  toArray() {                          // for debugging/printing
    const out = [];
    for (let cur = this.head; cur; cur = cur.next) out.push(cur.val);
    return out;
  }
}

// Helper to build a list from an array (used throughout the problems file)
function buildList(arr) {
  const dummy = new ListNode();
  let cur = dummy;
  for (const v of arr) { cur.next = new ListNode(v); cur = cur.next; }
  return dummy.next;
}
```

---

## ⚠️ Common Mistakes & Pitfalls

1. **Losing the rest of the list.** When rewiring, save `next` *before* overwriting `cur.next`, or you orphan everything after.
   ```javascript
   // BAD: cur.next = prev;  // lost the rest!
   const next = cur.next; cur.next = prev; // GOOD: save first
   ```

2. **Null-pointer dereference with fast/slow.** Always guard `fast && fast.next` before `fast.next.next`.

3. **Not using a dummy head.** Head insertions/removals become messy special cases; a sentinel removes them.

4. **Off-by-one in "nth from end."** Advance the lead pointer `n+1` steps (using a dummy) so `prev` lands just before the target.

5. **Infinite loop on a cycle.** If a list may contain a cycle, don't `while (cur)` blindly — detect cycles first.

6. **Returning `head` instead of the new head after reversal.** After reversing, the old head is now the tail; return `prev`/`dummy.next`.

---

## 🔗 How This Connects to Other Topics

- **Two Pointers** — fast/slow is a linked-list two-pointer pattern (folder 05).
- **Stacks** — palindrome/reverse can use a stack; recursion uses the call stack (folder 09).
- **Heaps** — merge k sorted lists with a min-heap (folder 16).
- **HashMaps** — node mapping for deep copy; LRU cache (folder 04).
- **Recursion** — many list operations have elegant recursive forms (folder 11).
- **Sorting** — merge sort is natural on linked lists (folder 13).

---

## 📚 Prerequisites

- [How Memory Works](../01-foundations/01-how-memory-works.md) — pointers/references are essential here.
- [Recursion & the Call Stack](../01-foundations/05-recursion-and-call-stack.md).
- [Two Pointers](../05-two-pointers/01-concepts-and-patterns.md) — fast/slow technique.

➡️ Practice: [02 · Interview Questions](./02-interview-questions.md)
