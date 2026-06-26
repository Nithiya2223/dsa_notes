# Queues — Interview Questions

## 📊 Problem Difficulty Map

| # | Problem | Difficulty | Companies | Pattern Used |
|---|---------|------------|-----------|--------------|
| 1 | Implement Queue using Stacks | Easy | Amazon, Microsoft | Two stacks (amortized) |
| 2 | Design Circular Queue | Medium | Amazon, Google | Ring buffer |
| 3 | Number of Recent Calls | Easy | Google | Timestamp queue |
| 4 | Sliding Window Maximum | Hard | Amazon, Google | Monotonic deque |
| 5 | First Unique Character in a String | Easy | Amazon, Meta | Frequency + queue/scan |
| 6 | Design Hit Counter | Medium | Dropbox, Google | Timestamp queue |
| 7 | Task Scheduler | Medium | Amazon, Meta | Greedy + queue/heap |

---

## Problems

---

### 1. Implement Queue using Stacks
**Difficulty:** Easy · **Asked at:** Amazon, Microsoft · **LeetCode #:** 232

#### 📋 Problem Statement
Implement a FIFO queue using only two LIFO stacks (push, pop, peek, empty).

#### 🔍 Pattern Recognition
- "queue from stacks" → an **input stack** and an **output stack**; reverse only when needed.

#### ⚡ Optimized Approach
**Key Insight:** push onto `in`; to dequeue, if `out` is empty pour `in` into `out` (reversing order), then pop `out`. Each element moves at most once between stacks → **amortized O(1)**.
**Complexity:** Amortized O(1) per op, O(n) space.
```javascript
class MyQueue {
  constructor() { this.in = []; this.out = []; }
  push(x) { this.in.push(x); }
  _shift() { if (!this.out.length) while (this.in.length) this.out.push(this.in.pop()); }
  pop() { this._shift(); return this.out.pop(); }
  peek() { this._shift(); return this.out.at(-1); }
  empty() { return !this.in.length && !this.out.length; }
}
```

#### 🧪 Walkthrough
push 1, push 2; pop → pours [2,1] into out, returns 1; peek → 2.

#### 🔁 Variations & Follow-ups
- Implement Stack using Queues (LC 225): push is O(n) by rotating the queue.

---

### 2. Design Circular Queue
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 622

#### 📋 Problem Statement
Implement a fixed-capacity circular queue: `enQueue`, `deQueue`, `Front`, `Rear`, `isEmpty`, `isFull`.

#### 🔍 Pattern Recognition
- "fixed capacity, reuse freed slots" → **ring buffer** with front index + count.

#### ⚡ Optimized Approach
**Complexity:** O(1) per op, O(k) space.
```javascript
class MyCircularQueue {
  constructor(k) { this.q = new Array(k); this.cap = k; this.front = 0; this.count = 0; }
  enQueue(v) {
    if (this.isFull()) return false;
    this.q[(this.front + this.count) % this.cap] = v;
    this.count++; return true;
  }
  deQueue() {
    if (this.isEmpty()) return false;
    this.front = (this.front + 1) % this.cap; this.count--; return true;
  }
  Front() { return this.isEmpty() ? -1 : this.q[this.front]; }
  Rear() { return this.isEmpty() ? -1 : this.q[(this.front + this.count - 1) % this.cap]; }
  isEmpty() { return this.count === 0; }
  isFull() { return this.count === this.cap; }
}
```

#### 🧪 Walkthrough
k=3: enQueue 1,2,3 (full), deQueue (front→1), enQueue 4 reuses slot 0.

#### 🔁 Variations & Follow-ups
- Circular Deque (LC 641): add/remove at both ends.

---

### 3. Number of Recent Calls
**Difficulty:** Easy · **Asked at:** Google · **LeetCode #:** 933

#### 📋 Problem Statement
`ping(t)` returns the number of calls in the inclusive window `[t-3000, t]`. Calls arrive in increasing `t`.

#### 🔍 Pattern Recognition
- "count events within a recent time window" → **queue of timestamps**, drop stale from the front.

#### ⚡ Optimized Approach
**Complexity:** Amortized O(1) per ping, O(window) space.
```javascript
class RecentCounter {
  constructor() { this.q = []; this.head = 0; }
  ping(t) {
    this.q.push(t);
    while (this.q[this.head] < t - 3000) this.head++; // evict stale (use index pointer)
    return this.q.length - this.head;
  }
}
```

#### 🧪 Walkthrough
ping(1)→1, ping(100)→2, ping(3001)→3, ping(3002)→3 (the 1 fell out of window).

#### 🔁 Variations & Follow-ups
- Generalizes to Hit Counter (problem 6) with a fixed window size.

---

### 4. Sliding Window Maximum
**Difficulty:** Hard · **Asked at:** Amazon, Google · **LeetCode #:** 239

#### 📋 Problem Statement
Maximum of each window of size `k`.

#### 🔍 Pattern Recognition
- "max within each window" → **monotonic deque** of indices (decreasing values); front = max.

#### 🐌 Brute Force
Recompute each window max → O(n·k).

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(k).
```javascript
function solveOptimal(nums, k) {
  const dq = [], res = [];   // dq holds indices, nums decreasing
  for (let i = 0; i < nums.length; i++) {
    while (dq.length && dq[0] <= i - k) dq.shift();              // drop out-of-window front
    while (dq.length && nums[dq.at(-1)] < nums[i]) dq.pop();     // drop smaller from back
    dq.push(i);
    if (i >= k - 1) res.push(nums[dq[0]]);
  }
  return res;
}
```

#### 🧪 Walkthrough
`[1,3,-1,-3,5,3,6,7], k=3` → `[3,3,5,5,6,7]`.

#### 🔁 Variations & Follow-ups
- Window minimum (flip comparison). Deep dive in folder 24.

---

### 5. First Unique Character in a String
**Difficulty:** Easy · **Asked at:** Amazon, Meta · **LeetCode #:** 387

#### 📋 Problem Statement
Return the index of the first non-repeating character, or -1.

#### 🔍 Pattern Recognition
- "first unique" → **frequency map** then scan; a **queue** of candidate indices fits the streaming variant.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(1) (26 letters).
```javascript
function solveOptimal(s) {
  const count = new Array(26).fill(0);
  for (const c of s) count[c.charCodeAt(0) - 97]++;
  for (let i = 0; i < s.length; i++)
    if (count[s.charCodeAt(i) - 97] === 1) return i;
  return -1;
}
```

#### 🧪 Walkthrough
`"leetcode"` → 'l' count 1 → index **0**. `"loveleetcode"` → first unique is 'v' at index **2**.

#### 🔁 Variations & Follow-ups
- **Streaming** (First Unique Number, LC 1429): maintain a queue of candidates + counts, popping from the front when a candidate becomes non-unique.

---

### 6. Design Hit Counter
**Difficulty:** Medium · **Asked at:** Dropbox, Google · **LeetCode #:** 362

#### 📋 Problem Statement
`hit(timestamp)` records a hit; `getHits(timestamp)` returns hits in the past 300 seconds.

#### 🔍 Pattern Recognition
- "count within last N seconds" → **queue of timestamps**, evict those older than the window.

#### ⚡ Optimized Approach
**Complexity:** Amortized O(1) per op, O(hits in window) space.
```javascript
class HitCounter {
  constructor() { this.q = []; this.head = 0; }
  hit(timestamp) { this.q.push(timestamp); }
  getHits(timestamp) {
    while (this.head < this.q.length && this.q[this.head] <= timestamp - 300) this.head++;
    return this.q.length - this.head;
  }
}
```

#### 🧪 Walkthrough
hits at 1,2,3; getHits(4)→3; getHits(300)→3; getHits(301)→2 (the t=1 hit expired).

#### 🔁 Variations & Follow-ups
- High-volume follow-up: bucket counts per second (fixed 300-size array) for O(1) space.

---

### 7. Task Scheduler
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 621

#### 📋 Problem Statement
Tasks with a cooldown `n` between identical tasks. Minimum total time (including idles).

#### 🔍 Pattern Recognition
- "schedule with cooldown" → greedy by **most frequent first**; a queue/heap models cooldown timing.

#### ⚡ Optimized Approach (math/greedy)
**Key Insight:** the most frequent task dictates the skeleton: `(maxFreq-1) * (n+1) + (#tasks with maxFreq)`; the answer is `max(that, total tasks)`.
**Complexity:** Time O(n), Space O(1).
```javascript
function solveOptimal(tasks, n) {
  const count = new Array(26).fill(0);
  for (const t of tasks) count[t.charCodeAt(0) - 65]++;
  const maxFreq = Math.max(...count);
  const maxCount = count.filter(c => c === maxFreq).length; // tasks tied for most frequent
  const intervals = (maxFreq - 1) * (n + 1) + maxCount;
  return Math.max(intervals, tasks.length);
}
```

#### 🧪 Walkthrough
`["A","A","A","B","B","B"], n=2` → `A B idle A B idle A B` = **8**.

#### 🔁 Variations & Follow-ups
- Simulation with a max-heap + cooldown queue gives the same answer and the actual order (folder 16).

➡️ Next: [03 · Advanced & Extras](./03-advanced-and-extras.md)
