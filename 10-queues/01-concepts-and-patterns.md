# Queues — Concepts & Patterns

## 🧭 What is a Queue?

A **queue** is a **FIFO** (First-In, First-Out) collection: items leave in the same order they
arrived. You **enqueue** at the back and **dequeue** from the front. It's the natural structure for
"process in arrival order" and the engine of **BFS** (breadth-first search).

A **deque** (double-ended queue) allows add/remove at **both** ends and underlies the monotonic-deque
window-max pattern.

```javascript
const queue = [];
queue.push(1); queue.push(2); // enqueue at back -> [1, 2]
queue.shift();                // dequeue from front -> 1   (⚠️ O(n) on JS arrays!)
```

> ⚠️ `Array.shift()` is **O(n)** (it reindexes). For an efficient queue, use a **linked list**, a
> **circular buffer**, or **two stacks** — covered below.

---

## 🖥️ How it works in memory

The conceptual challenge: enqueue at one end, dequeue at the other. A naive array dequeues with
`shift()`, which moves every remaining element left → O(n). Real queues avoid this:

```
Naive array queue (BAD):
  dequeue -> shift() reindexes all remaining -> O(n)
  [A][B][C][D]  -- remove A -->  [B][C][D]  (B,C,D all moved)

Circular buffer (GOOD): two indices wrap around a fixed array -> O(1)
  front↓           rear↓
  [ _ ][ B ][ C ][ D ]      enqueue at rear, dequeue at front, wrap with % capacity
  dequeue just moves front++  (no shifting)

Linked-list queue (GOOD): keep head + tail pointers -> O(1) both ends
  head→[A]→[B]→[C]←tail      dequeue from head, enqueue at tail
```

**Why circular/linked is O(1):** you only update index/pointer variables — no element ever moves.
The circular buffer reuses freed slots by wrapping the rear index modulo the capacity.

---

## ⚙️ Core Operations & Complexity

| Operation | Time | Space | Why |
|-----------|------|-------|-----|
| Enqueue (back) | O(1) | O(1) | Append at tail (linked/circular) |
| Dequeue (front) | O(1)* | O(1) | *O(n) if using array `shift()`; O(1) with proper impl |
| Peek front | O(1) | O(1) | Read front index/head |
| isEmpty / size | O(1) | O(1) | Track count |
| Search | O(n) | O(1) | Scan |
| Deque add/remove both ends | O(1) | O(1) | Linked list / array with two indices |

---

## 🍎 Analogy

A queue is a **line at a coffee shop**. The first person to arrive is the first served (FIFO); new
arrivals join the back. Nobody (politely) cuts in or leaves from the middle. BFS explores a graph
exactly like serving a line: everyone currently waiting (the current "level") is served before the
people they invite (the next level).

---

## 🔍 Pattern Recognition — When to Use This

### Trigger words & phrases
- "**shortest path** in an **unweighted** graph/grid" → **BFS with a queue**.
- "**level order** / level by level / by distance" → BFS.
- "**process in arrival order** / scheduling / streaming" → queue.
- "**sliding window maximum / minimum**" → **monotonic deque** (folder 24).
- "**rotting / spreading** simultaneously from multiple sources" → multi-source BFS.
- "**recent calls / hit counter** in a time window" → queue of timestamps.
- "implement queue/stack with the other" → two-structure trick.

### Problem shape signals
- You must handle items **oldest-first**.
- You're doing **breadth-first** exploration (nearest first).
- You need a **window** with efficient both-end access → deque.

### Decision flowchart
```mermaid
flowchart TD
    A[Problem] --> B{Explore nearest-first / level-by-level / shortest unweighted path?}
    B -->|Yes| C[BFS with a queue]
    B -->|No| D{Need max/min within a sliding window?}
    D -->|Yes| E[Monotonic deque (folder 24)]
    D -->|No| F{Process events in arrival order / time window?}
    F -->|Yes| G[Plain FIFO queue]
    F -->|No| H{Add/remove at BOTH ends?}
    H -->|Yes| I[Deque]
```

---

## 🧩 Core Patterns in This Topic

### 1. BFS Level-Order
- **When:** shortest unweighted path, level traversal, multi-source spread.
- **Template:**
  ```javascript
  const queue = [start];
  const visited = new Set([start]);
  while (queue.length) {
    const levelSize = queue.length;            // process one level at a time
    for (let i = 0; i < levelSize; i++) {
      const node = queue.shift();              // (use an index pointer for O(1))
      for (const next of neighbors(node))
        if (!visited.has(next)) { visited.add(next); queue.push(next); }
    }
  }
  ```

### 2. Circular Buffer (fixed-capacity queue)
- **When:** "design circular queue," ring buffers, bounded streams.
- **Idea:** front/rear indices wrap with `% capacity`.

### 3. Two Stacks → Queue
- **When:** "implement queue using stacks." `in` stack for enqueue, `out` stack for dequeue.
- **Idea:** move from `in` to `out` only when `out` is empty → amortized O(1).

### 4. Monotonic Deque (window extrema)
- **When:** sliding window max/min. Front holds the current extremum (folder 24).

### 5. Queue of Timestamps (time-window counting)
- **When:** hit counter, recent calls within last N units. Dequeue stale timestamps from the front.

---

## 🔧 JavaScript Implementation (O(1) queue variants)

```javascript
// --- Queue using a linked list: true O(1) enqueue & dequeue ---
class Queue {
  constructor() { this.head = null; this.tail = null; this._size = 0; }
  enqueue(val) {
    const node = { val, next: null };
    if (this.tail) this.tail.next = node; else this.head = node;
    this.tail = node;
    this._size++;
  }
  dequeue() {
    if (!this.head) return undefined;
    const val = this.head.val;
    this.head = this.head.next;
    if (!this.head) this.tail = null;
    this._size--;
    return val;
  }
  peek() { return this.head ? this.head.val : undefined; }
  get size() { return this._size; }
}

// --- Circular queue (fixed capacity) ---
class CircularQueue {
  constructor(k) { this.q = new Array(k); this.cap = k; this.front = 0; this.count = 0; }
  enqueue(val) {
    if (this.count === this.cap) return false;
    this.q[(this.front + this.count) % this.cap] = val; // place at rear (wraps)
    this.count++;
    return true;
  }
  dequeue() {
    if (this.count === 0) return false;
    this.front = (this.front + 1) % this.cap;            // advance front (wraps)
    this.count--;
    return true;
  }
  isEmpty() { return this.count === 0; }
  isFull() { return this.count === this.cap; }
}

// --- Efficient array queue using an index pointer (avoids O(n) shift) ---
class FastQueue {
  constructor() { this.items = []; this.head = 0; }
  enqueue(x) { this.items.push(x); }
  dequeue() {
    if (this.head >= this.items.length) return undefined;
    const x = this.items[this.head++];
    if (this.head > 1000 && this.head * 2 > this.items.length) { // occasional compaction
      this.items = this.items.slice(this.head); this.head = 0;
    }
    return x;
  }
}
```

---

## ⚠️ Common Mistakes & Pitfalls

1. **Using `Array.shift()` for the queue front.** It's O(n) → an O(n²) BFS on large inputs. Use an
   index pointer, a linked list, or a deque.

2. **Forgetting `visited` in BFS** → infinite loops on cyclic graphs and exponential revisits.

3. **Marking visited at dequeue instead of enqueue.** Mark when you *enqueue* a node; otherwise the
   same node can be added many times before it's processed.

4. **Losing track of level boundaries.** Capture `levelSize = queue.length` *before* the inner loop
   for true level-order processing.

5. **Off-by-one in circular buffer** wrap-around (`(front + count) % cap`); test full/empty edges.

6. **Confusing queue (FIFO) with stack (LIFO).** BFS needs a queue; DFS needs a stack/recursion.

---

## 🔗 How This Connects to Other Topics

- **Graphs/Trees** — BFS is queue-driven (folders 14, 18).
- **Stacks** — implement one with the other; deque combines both (folder 09).
- **Sliding Window / Monotonic Deque** — window extrema (folders 06, 24).
- **Heaps** — a *priority* queue orders by priority, not arrival (folder 16).
- **Design problems** — hit counters, schedulers, rate limiters.

---

## 📚 Prerequisites

- [Arrays](../02-arrays/01-concepts-and-patterns.md) and [Linked Lists](../08-linked-lists/01-concepts-and-patterns.md) — backing structures.
- [Stacks](../09-stacks/01-concepts-and-patterns.md) — for the two-stacks trick.

➡️ Practice: [02 · Interview Questions](./02-interview-questions.md)
