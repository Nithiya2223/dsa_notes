# Linked Lists — Interview Questions

> All problems assume `class ListNode { constructor(val=0, next=null){ this.val=val; this.next=next; } }`.

## 📊 Problem Difficulty Map

| # | Problem | Difficulty | Companies | Pattern Used |
|---|---------|------------|-----------|--------------|
| 1 | Reverse Linked List | Easy | Amazon, Meta, Microsoft | Pointer reversal |
| 2 | Merge Two Sorted Lists | Easy | Amazon, Meta, Apple | Two-pointer merge |
| 3 | Linked List Cycle | Easy | Amazon, Microsoft | Fast & slow |
| 4 | Remove Nth Node From End | Medium | Amazon, Meta | Runner with gap |
| 5 | Reorder List | Medium | Amazon, Meta | Middle + reverse + merge |
| 6 | Add Two Numbers | Medium | Amazon, Microsoft | Digit-by-digit + carry |
| 7 | Copy List with Random Pointer | Medium | Amazon, Meta | HashMap node map |
| 8 | Find the Duplicate Number | Medium | Amazon, Google | Floyd on array-as-list |
| 9 | Palindrome Linked List | Easy | Amazon, Meta | Middle + reverse half |
| 10 | Merge K Sorted Lists | Hard | Amazon, Google, Meta | Min-heap / divide&conquer |
| 11 | Reverse Nodes in k-Group | Hard | Amazon, Microsoft | Group reversal |
| 12 | LRU Cache | Medium | Amazon, Meta, Google | HashMap + doubly linked list |

---

## Problems

---

### 1. Reverse Linked List
**Difficulty:** Easy · **Asked at:** Amazon, Meta, Microsoft · **LeetCode #:** 206

#### 📋 Problem Statement
Reverse a singly linked list; return the new head.

#### 🔍 Pattern Recognition
- "reverse a list" → iterative **prev/cur/next** pointer flipping.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(head) {
  let prev = null, cur = head;
  while (cur) {
    const next = cur.next; // save the rest before overwriting
    cur.next = prev;        // flip pointer
    prev = cur;             // advance prev
    cur = next;             // advance cur
  }
  return prev;              // new head
}
```

#### 🧪 Walkthrough
`1→2→3`: after each step prev grows `1`, `2→1`, `3→2→1`; return `3→2→1`.

#### 🔁 Variations & Follow-ups
- Recursive version (O(n) stack). Reverse a sublist `[m, n]` (LC 92).

---

### 2. Merge Two Sorted Lists
**Difficulty:** Easy · **Asked at:** Amazon, Meta, Apple · **LeetCode #:** 21

#### 📋 Problem Statement
Merge two sorted lists into one sorted list.

#### 🔍 Pattern Recognition
- "merge two sorted" → **two-pointer merge** with a dummy head.

#### ⚡ Optimized Approach
**Complexity:** Time O(n+m), Space O(1).
```javascript
function solveOptimal(l1, l2) {
  const dummy = new ListNode();
  let tail = dummy;
  while (l1 && l2) {
    if (l1.val <= l2.val) { tail.next = l1; l1 = l1.next; }
    else { tail.next = l2; l2 = l2.next; }
    tail = tail.next;
  }
  tail.next = l1 || l2;   // attach the remaining tail
  return dummy.next;
}
```

#### 🧪 Walkthrough
`1→2→4` & `1→3→4` → `1→1→2→3→4→4`.

#### 🔁 Variations & Follow-ups
- K lists → problem 10. Recursive merge is also clean.

---

### 3. Linked List Cycle
**Difficulty:** Easy · **Asked at:** Amazon, Microsoft · **LeetCode #:** 141

#### 📋 Problem Statement
Does the list contain a cycle?

#### 🔍 Pattern Recognition
- "cycle?" → **Floyd's fast & slow**; if they meet, there's a loop.

#### 🐌 Brute Force
HashSet of visited nodes → O(n) time, O(n) space.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(head) {
  let slow = head, fast = head;
  while (fast && fast.next) {
    slow = slow.next;
    fast = fast.next.next;
    if (slow === fast) return true;
  }
  return false;
}
```

#### 🧪 Walkthrough
If a loop exists, the faster pointer laps the slower and they collide; otherwise fast hits null.

#### 🔁 Variations & Follow-ups
- Return the cycle start (LC 142): reset one pointer to head, advance both at 1×.

---

### 4. Remove Nth Node From End of List
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 19

#### 📋 Problem Statement
Remove the nth node from the end and return the head.

#### 🔍 Pattern Recognition
- "nth from the end, one pass" → **two pointers with an n-gap**.

#### ⚡ Optimized Approach
**Key Insight:** advance `fast` n+1 steps from a dummy; then move both until `fast` is null — `slow` is just before the target.
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(head, n) {
  const dummy = new ListNode(0, head);
  let fast = dummy, slow = dummy;
  for (let i = 0; i <= n; i++) fast = fast.next; // gap of n+1
  while (fast) { fast = fast.next; slow = slow.next; }
  slow.next = slow.next.next;                    // skip the target
  return dummy.next;
}
```

#### 🧪 Walkthrough
`1→2→3→4→5, n=2`: slow lands on `3`, remove `4` → `1→2→3→5`.

#### 🔁 Variations & Follow-ups
- The dummy handles removing the head (n = length).

---

### 5. Reorder List
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 143

#### 📋 Problem Statement
Reorder `L0→L1→…→Ln` to `L0→Ln→L1→Ln-1→…` in place.

#### 🔍 Pattern Recognition
- "interleave front and back" → **find middle (fast/slow) + reverse second half + merge**.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(head) {
  if (!head || !head.next) return;
  // 1) find middle
  let slow = head, fast = head;
  while (fast.next && fast.next.next) { slow = slow.next; fast = fast.next.next; }
  // 2) reverse second half
  let prev = null, cur = slow.next;
  slow.next = null;
  while (cur) { const next = cur.next; cur.next = prev; prev = cur; cur = next; }
  // 3) merge two halves
  let first = head, second = prev;
  while (second) {
    const t1 = first.next, t2 = second.next;
    first.next = second; second.next = t1;
    first = t1; second = t2;
  }
}
```

#### 🧪 Walkthrough
`1→2→3→4` → middle split `1→2` / `3→4`(reversed `4→3`) → merge → `1→4→2→3`.

#### 🔁 Variations & Follow-ups
- Same building blocks as Palindrome Linked List.

---

### 6. Add Two Numbers
**Difficulty:** Medium · **Asked at:** Amazon, Microsoft · **LeetCode #:** 2

#### 📋 Problem Statement
Two numbers as lists (digits reversed). Return their sum as a list.

#### 🔍 Pattern Recognition
- "add digit by digit with carry" → simultaneous traversal + carry.

#### ⚡ Optimized Approach
**Complexity:** Time O(max(n,m)), Space O(max(n,m)).
```javascript
function solveOptimal(l1, l2) {
  const dummy = new ListNode();
  let tail = dummy, carry = 0;
  while (l1 || l2 || carry) {
    const sum = (l1?.val || 0) + (l2?.val || 0) + carry;
    carry = Math.floor(sum / 10);
    tail.next = new ListNode(sum % 10);
    tail = tail.next;
    l1 = l1?.next; l2 = l2?.next;
  }
  return dummy.next;
}
```

#### 🧪 Walkthrough
`(2→4→3)+(5→6→4)` = 342+465 = 807 → `7→0→8`.

#### 🔁 Variations & Follow-ups
- Digits stored forward (LC 445): reverse first or use stacks.

---

### 7. Copy List with Random Pointer
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 138

#### 📋 Problem Statement
Deep copy a list where each node has a `random` pointer to any node (or null).

#### 🔍 Pattern Recognition
- "deep copy with extra pointers" → **hashmap old→new**, then wire up next/random.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(n) (O(1) with interleaving trick).
```javascript
function solveOptimal(head) {
  if (!head) return null;
  const map = new Map();
  for (let cur = head; cur; cur = cur.next) map.set(cur, new ListNode(cur.val));
  for (let cur = head; cur; cur = cur.next) {
    map.get(cur).next = map.get(cur.next) || null;
    map.get(cur).random = map.get(cur.random) || null;
  }
  return map.get(head);
}
```

#### 🧪 Walkthrough
Pass 1 clones nodes; pass 2 connects each clone's next/random via the map.

#### 🔁 Variations & Follow-ups
- O(1) space: interleave copies (A→A'→B→B'…), set randoms, then split.

---

### 8. Find the Duplicate Number
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 287

#### 📋 Problem Statement
Array of n+1 ints in `[1, n]`; exactly one value repeats. Find it without modifying the array, O(1) space.

#### 🔍 Pattern Recognition
- "find duplicate, O(1) space, no modify" → treat `nums[i]` as a **next pointer** and apply **Floyd's cycle detection**.

#### ⚡ Optimized Approach
**Key Insight:** `i → nums[i]` forms a linked list with a cycle whose entrance is the duplicate.
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(nums) {
  let slow = nums[0], fast = nums[0];
  do { slow = nums[slow]; fast = nums[nums[fast]]; } while (slow !== fast);
  slow = nums[0];
  while (slow !== fast) { slow = nums[slow]; fast = nums[fast]; }
  return slow;
}
```

#### 🧪 Walkthrough
`[1,3,4,2,2]`: pointers traverse the implicit cycle; meeting + reset finds **2**.

#### 🔁 Variations & Follow-ups
- If modification allowed → index-as-hash marking (folder 02 advanced).

---

### 9. Palindrome Linked List
**Difficulty:** Easy · **Asked at:** Amazon, Meta · **LeetCode #:** 234

#### 📋 Problem Statement
Is the list a palindrome? O(n) time, O(1) space.

#### 🔍 Pattern Recognition
- "palindrome list, O(1) space" → **find middle + reverse second half + compare**.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(head) {
  let slow = head, fast = head;
  while (fast && fast.next) { slow = slow.next; fast = fast.next.next; } // middle
  let prev = null;
  while (slow) { const next = slow.next; slow.next = prev; prev = slow; slow = next; } // reverse 2nd half
  let left = head, right = prev;
  while (right) { if (left.val !== right.val) return false; left = left.next; right = right.next; }
  return true;
}
```

#### 🧪 Walkthrough
`1→2→2→1`: reverse second half `1→2`; compare with first half → equal → true.

#### 🔁 Variations & Follow-ups
- Simpler O(n) space: copy values to an array, two-pointer compare.

---

### 10. Merge K Sorted Lists
**Difficulty:** Hard · **Asked at:** Amazon, Google, Meta · **LeetCode #:** 23

#### 📋 Problem Statement
Merge `k` sorted lists into one sorted list.

#### 🔍 Pattern Recognition
- "merge k sorted" → **min-heap** of current heads, or **divide & conquer** pairwise merge.

#### ⚡ Optimized Approach (divide & conquer)
**Complexity:** Time O(N log k), Space O(1) extra (excluding recursion).
```javascript
function solveOptimal(lists) {
  if (lists.length === 0) return null;
  const mergeTwo = (a, b) => {
    const dummy = new ListNode(); let t = dummy;
    while (a && b) { if (a.val <= b.val) { t.next = a; a = a.next; } else { t.next = b; b = b.next; } t = t.next; }
    t.next = a || b; return dummy.next;
  };
  while (lists.length > 1) {
    const merged = [];
    for (let i = 0; i < lists.length; i += 2)
      merged.push(mergeTwo(lists[i], lists[i + 1] || null));
    lists = merged;
  }
  return lists[0];
}
```

#### 🧪 Walkthrough
Pairwise merge halves the list count each round → log k rounds, each touching all N nodes.

#### 🔁 Variations & Follow-ups
- Min-heap approach: push k heads, pop smallest, push its next (folder 16).

---

### 11. Reverse Nodes in k-Group
**Difficulty:** Hard · **Asked at:** Amazon, Microsoft · **LeetCode #:** 25

#### 📋 Problem Statement
Reverse the list in groups of `k`; leftover tail (< k) stays as is.

#### 🔍 Pattern Recognition
- "reverse in groups" → reverse a window of k, reconnect, repeat.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(head, k) {
  const dummy = new ListNode(0, head);
  let groupPrev = dummy;
  while (true) {
    let kth = groupPrev;
    for (let i = 0; i < k && kth; i++) kth = kth.next; // find kth node
    if (!kth) break;                                    // fewer than k left
    const groupNext = kth.next;
    // reverse the group
    let prev = groupNext, cur = groupPrev.next;
    while (cur !== groupNext) { const next = cur.next; cur.next = prev; prev = cur; cur = next; }
    const newGroupPrev = groupPrev.next; // old first node is now the group tail
    groupPrev.next = kth;
    groupPrev = newGroupPrev;
  }
  return dummy.next;
}
```

#### 🧪 Walkthrough
`1→2→3→4→5, k=2` → `2→1→4→3→5`.

#### 🔁 Variations & Follow-ups
- k = 2 → Swap Nodes in Pairs (LC 24).

---

### 12. LRU Cache
**Difficulty:** Medium · **Asked at:** Amazon, Meta, Google · **LeetCode #:** 146

#### 📋 Problem Statement
Design a cache with O(1) `get` and `put`, evicting the least-recently-used entry at capacity.

#### 🔍 Pattern Recognition
- "O(1) get/put + eviction order" → **HashMap (key→node) + doubly linked list** (recency order).

#### ⚡ Optimized Approach
**Key Insight:** the DLL keeps recency order (most recent near head); the map gives O(1) node access.
**Complexity:** O(1) per op, O(capacity) space.
```javascript
class LRUCache {
  constructor(capacity) {
    this.cap = capacity;
    this.map = new Map();                      // key -> node
    this.head = { }; this.tail = { };          // sentinels
    this.head.next = this.tail; this.tail.prev = this.head;
  }
  _remove(node) { node.prev.next = node.next; node.next.prev = node.prev; }
  _addFront(node) {                            // most-recently-used at front
    node.next = this.head.next; node.prev = this.head;
    this.head.next.prev = node; this.head.next = node;
  }
  get(key) {
    if (!this.map.has(key)) return -1;
    const node = this.map.get(key);
    this._remove(node); this._addFront(node);  // mark as recently used
    return node.val;
  }
  put(key, value) {
    if (this.map.has(key)) this._remove(this.map.get(key));
    const node = { key, val: value };
    this._addFront(node);
    this.map.set(key, node);
    if (this.map.size > this.cap) {             // evict LRU (just before tail)
      const lru = this.tail.prev;
      this._remove(lru);
      this.map.delete(lru.key);
    }
  }
}
```

#### 🧪 Walkthrough
cap 2: put(1,1), put(2,2), get(1)→1 (1 now MRU), put(3,3) evicts 2, get(2)→-1.

#### 🔁 Variations & Follow-ups
- **LFU Cache** (LC 460): frequency buckets + DLLs. **All O(1)** structures are a common follow-up.

➡️ Next: [03 · Advanced & Extras](./03-advanced-and-extras.md)
