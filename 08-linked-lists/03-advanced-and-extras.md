# Linked Lists — Advanced Topics & Extras

## 🚀 Advanced Patterns

### 1. Floyd's full toolkit
Detect a cycle, find its **entry**, and compute its **length** — all O(1) space. Also powers *Find
the Duplicate Number* by treating array indices as next-pointers.

### 2. In-place O(1) deep copy (interleaving)
Copy List with Random Pointer without a hashmap: weave copies between originals (A→A'→B→B'→…),
assign `A'.random = A.random.next`, then unzip the two lists.

### 3. Group / windowed reversal
Reverse Nodes in k-Group, Swap Nodes in Pairs, Reverse Sublist [m,n] — reverse a bounded window and
stitch the boundaries back. The trick is tracking the four boundary pointers carefully.

### 4. Merge sort on a linked list
The natural O(n log n), O(1)-extra sort for lists (no random access needed): split at the middle
(fast/slow), recursively sort, merge. Used in "Sort List" (LC 148).

### 5. Doubly linked list + hashmap (O(1) ordered cache)
LRU/LFU caches, browser history, MRU lists — the DLL gives O(1) move/remove, the map gives O(1)
lookup. The single most common "design" application of linked lists.

### 6. Recursive list manipulation
Reverse, merge, and add-two-numbers all have elegant recursive forms — but mind the O(n) call stack
for long lists.

---

## 🧠 Edge Cases to Always Check

- **Empty list** (`head === null`) and **single node**.
- **Two nodes** — many fast/slow and reversal bugs surface here.
- **Cycle present** — don't loop with `while (cur)` if a cycle is possible.
- **Removing the head** — use a dummy/sentinel to avoid special-casing.
- **n equals list length** in "nth from end" — must remove the head.
- **Even vs odd length** — "middle" definition differs; pick first vs second middle deliberately.
- **Duplicate values** vs **same node** — compare by reference (`===`) for cycle/identity, by `.val` for content.

---

## 🔗 Hybrid Problems

1. **LRU Cache** = Doubly Linked List + HashMap (folder 04).
2. **Merge K Sorted Lists** = Linked List + Min-Heap (folder 16).
3. **Find the Duplicate Number** = Linked List (Floyd) on an array (folder 05).
4. **Sort List** = Linked List + Merge Sort (folder 13).
5. **Palindrome / Reorder List** = Fast-slow + reversal (folder 05).
6. **Flatten a Multilevel DLL** = DLL + DFS/stack.

---

## 🎯 Google / Meta / Amazon Specific Patterns

- **Google:** Copy List with Random Pointer (O(1) interleaving), Reverse Nodes in k-Group, Merge K Lists — pointer-precision and clean boundaries.
- **Meta:** Reverse Linked List, Reorder List, LRU Cache, Add Two Numbers — fast and bug-free; LRU appears constantly.
- **Amazon:** LRU Cache, Merge Two/K Sorted Lists, Remove Nth From End, cycle detection — design + traversal, edge-case heavy.

---

## ⏱️ Time Management in Interviews

- **Clarify (1 min):** singly or doubly? can it have a cycle? is O(1) space required? mutate input ok?
- **Reach for the right tool fast:** cycle/middle/nth → fast-slow; reverse → prev/cur/next; insert/remove → dummy head; copy → map.
- **Draw the pointers** on the whiteboard — linked-list bugs are almost always a mis-wired pointer.
- **Test on empty, single, two nodes** explicitly.

**Say out loud:** "I'll use a dummy head so removing the actual head isn't a special case," and "I save `next` before flipping to avoid orphaning the rest of the list."

---

## 📝 Template to Memorize

**Iterative reversal** (the most reused linked-list snippet):
```javascript
let prev = null, cur = head;
while (cur) {
  const next = cur.next; // 1) save
  cur.next = prev;        // 2) flip
  prev = cur;             // 3) advance prev
  cur = next;             // 4) advance cur
}
return prev;              // new head
```

**Dummy head + fast/slow** (insert/remove + middle/cycle):
```javascript
const dummy = new ListNode(0, head);
let slow = head, fast = head;
while (fast && fast.next) { slow = slow.next; fast = fast.next.next; }
// slow = middle; for removal logic, walk prev from dummy
```

---

## 🔄 Similar Topics — How to Distinguish

| Situation | Linked list technique | Not | Why |
|-----------|----------------------|-----|-----|
| detect loop / find middle / nth-from-end | **fast & slow** | hashset (works but O(n) space) | O(1) space, single pass |
| reverse all or a window | **prev/cur/next reversal** | recursion (O(n) stack) | O(1) space, no overflow |
| O(1)-ordered cache | **DLL + hashmap** | array | array reorder is O(n) |
| merge k sorted | **heap or D&C** | repeated 2-way from scratch | avoids O(kN) |
| random access by index | (lists are bad at this) | **use an array** | arrays give O(1) access |

> Rule: **traversal tricks → fast/slow; structure edits → dummy head + pointer rewiring; ordered O(1) cache → DLL + map; if you need random access, an array is the wrong-to-right fix.**

➡️ Next module: [09 · Stacks](../09-stacks/01-concepts-and-patterns.md)
