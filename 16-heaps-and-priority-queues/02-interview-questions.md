# Heaps & Priority Queues — Interview Questions

> Problems assume the `Heap` class from `01-concepts-and-patterns.md` (min-heap with `(a,b)=>a-b`, max-heap with `(a,b)=>b-a`).

## 📊 Problem Difficulty Map

| # | Problem | Difficulty | Companies | Pattern Used |
|---|---------|------------|-----------|--------------|
| 1 | Kth Largest Element in an Array | Medium | Amazon, Meta, Google | Size-k min-heap |
| 2 | K Closest Points to Origin | Medium | Amazon, Meta | Size-k max-heap |
| 3 | Top K Frequent Elements | Medium | Amazon, Meta, Google | Freq map + heap |
| 4 | Find Median from Data Stream | Hard | Amazon, Google, Meta | Two heaps |
| 5 | Task Scheduler | Medium | Amazon, Meta | Max-heap + cooldown |
| 6 | Design Twitter | Medium | Amazon, Twitter | Merge feeds with heap |
| 7 | Merge K Sorted Lists | Hard | Amazon, Google, Meta | Min-heap k-way merge |
| 8 | Reorganize String | Medium | Amazon, Google | Max-heap greedy |

---

## Problems

---

### 1. Kth Largest Element in an Array
**Difficulty:** Medium · **Asked at:** Amazon, Meta, Google · **LeetCode #:** 215

#### 📋 Problem Statement
Return the kth largest element (not the kth distinct).

#### 🔍 Pattern Recognition
- "kth largest" → **min-heap of size k**; the root is the kth largest.

#### 🐌 Brute Force
Sort descending, take index k-1 → O(n log n).

#### ⚡ Optimized Approach
**Key Insight:** keep only the k largest seen; the smallest of those (heap root) is the answer.
**Complexity:** Time O(n log k), Space O(k).
```javascript
function solveOptimal(nums, k) {
  const minHeap = new Heap((a, b) => a - b);
  for (const x of nums) {
    minHeap.push(x);
    if (minHeap.size() > k) minHeap.pop(); // evict smallest → keep k largest
  }
  return minHeap.peek();
}
```

#### 🧪 Walkthrough
`[3,2,1,5,6,4], k=2` → heap keeps {5,6} → root **5**.

#### 🔁 Variations & Follow-ups
- Quickselect gives O(n) average without a heap (folder 13).

---

### 2. K Closest Points to Origin
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 973

#### 📋 Problem Statement
Return the k points closest to the origin.

#### 🔍 Pattern Recognition
- "k closest" → **max-heap of size k** keyed by distance (evict the farthest).

#### ⚡ Optimized Approach
**Complexity:** Time O(n log k), Space O(k).
```javascript
function solveOptimal(points, k) {
  const maxHeap = new Heap((a, b) => b.d - a.d); // farthest on top
  for (const [x, y] of points) {
    maxHeap.push({ d: x * x + y * y, p: [x, y] }); // squared distance (no sqrt needed)
    if (maxHeap.size() > k) maxHeap.pop();          // drop the farthest
  }
  return maxHeap.data.map(o => o.p);
}
```

#### 🧪 Walkthrough
`[[1,3],[-2,2]], k=1` → keeps `[-2,2]` (distance 8 < 10).

#### 🔁 Variations & Follow-ups
- Quickselect on distance is O(n) average.

---

### 3. Top K Frequent Elements
**Difficulty:** Medium · **Asked at:** Amazon, Meta, Google · **LeetCode #:** 347

#### 📋 Problem Statement
Return the k most frequent elements.

#### 🔍 Pattern Recognition
- "k most frequent" → **frequency map** + **min-heap of size k** (by frequency).

#### ⚡ Optimized Approach
**Complexity:** Time O(n log k), Space O(n).
```javascript
function solveOptimal(nums, k) {
  const freq = new Map();
  for (const x of nums) freq.set(x, (freq.get(x) || 0) + 1);
  const minHeap = new Heap((a, b) => a[1] - b[1]); // [val, count], smallest count on top
  for (const entry of freq) {
    minHeap.push(entry);
    if (minHeap.size() > k) minHeap.pop();
  }
  return minHeap.data.map(e => e[0]);
}
```

#### 🧪 Walkthrough
`[1,1,1,2,2,3], k=2` → heap keeps {1:3, 2:2} → `[1,2]`.

#### 🔁 Variations & Follow-ups
- Bucket sort by frequency gives O(n) (folder 04).

---

### 4. Find Median from Data Stream
**Difficulty:** Hard · **Asked at:** Amazon, Google, Meta · **LeetCode #:** 295

#### 📋 Problem Statement
Support `addNum(x)` and `findMedian()` over a growing stream.

#### 🔍 Pattern Recognition
- "running median" → **two heaps**: a max-heap for the lower half, a min-heap for the upper half.

#### ⚡ Optimized Approach
**Key Insight:** keep the halves balanced; the median is the top(s).
**Complexity:** add O(log n), find O(1), Space O(n).
```javascript
class MedianFinder {
  constructor() {
    this.low = new Heap((a, b) => b - a);  // max-heap: lower half
    this.high = new Heap((a, b) => a - b); // min-heap: upper half
  }
  addNum(num) {
    this.low.push(num);
    this.high.push(this.low.pop());        // move largest of low to high
    if (this.high.size() > this.low.size())// rebalance so low has the extra (or equal)
      this.low.push(this.high.pop());
  }
  findMedian() {
    if (this.low.size() > this.high.size()) return this.low.peek();
    return (this.low.peek() + this.high.peek()) / 2;
  }
}
```

#### 🧪 Walkthrough
add 1, add 2 → median 1.5; add 3 → median 2.

#### 🔁 Variations & Follow-ups
- Sliding Window Median (LC 480): add removal (lazy deletion or multiset).

---

### 5. Task Scheduler
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 621

#### 📋 Problem Statement
Tasks with cooldown `n` between identical tasks; minimum total intervals.

#### 🔍 Pattern Recognition
- "schedule with cooldown, most frequent matters" → **max-heap** + a cooldown queue (or the math formula).

#### ⚡ Optimized Approach (heap simulation)
**Complexity:** Time O(total log 26), Space O(26).
```javascript
function solveOptimal(tasks, n) {
  const count = new Map();
  for (const t of tasks) count.set(t, (count.get(t) || 0) + 1);
  const maxHeap = new Heap((a, b) => b - a);
  for (const c of count.values()) maxHeap.push(c);
  let time = 0;
  const cooldown = []; // [readyTime, remainingCount]
  while (maxHeap.size() || cooldown.length) {
    time++;
    if (maxHeap.size()) {
      const remaining = maxHeap.pop() - 1;        // run one instance
      if (remaining > 0) cooldown.push([time + n, remaining]);
    }
    if (cooldown.length && cooldown[0][0] === time) maxHeap.push(cooldown.shift()[1]); // ready again
  }
  return time;
}
```

#### 🧪 Walkthrough
`["A","A","A","B","B","B"], n=2` → **8** (A B idle A B idle A B).

#### 🔁 Variations & Follow-ups
- O(1) math formula in folder 10; the heap gives the actual ordering.

---

### 6. Design Twitter
**Difficulty:** Medium · **Asked at:** Amazon, Twitter · **LeetCode #:** 355

#### 📋 Problem Statement
Support `postTweet`, `follow`, `unfollow`, and `getNewsFeed` (10 most recent tweets from self + followees).

#### 🔍 Pattern Recognition
- "merge most-recent across multiple sources" → **max-heap** on timestamps (k-way merge of feeds).

#### ⚡ Optimized Approach
**Complexity:** getNewsFeed O(F log F + 10 log F), Space O(users + tweets).
```javascript
class Twitter {
  constructor() { this.time = 0; this.tweets = new Map(); this.following = new Map(); }
  postTweet(userId, tweetId) {
    if (!this.tweets.has(userId)) this.tweets.set(userId, []);
    this.tweets.get(userId).push([this.time++, tweetId]);
  }
  getNewsFeed(userId) {
    const maxHeap = new Heap((a, b) => b[0] - a[0]); // newest first
    const users = new Set(this.following.get(userId) || []);
    users.add(userId);
    for (const u of users) for (const t of (this.tweets.get(u) || [])) maxHeap.push(t);
    const feed = [];
    while (maxHeap.size() && feed.length < 10) feed.push(maxHeap.pop()[1]);
    return feed;
  }
  follow(a, b) { if (!this.following.has(a)) this.following.set(a, new Set()); this.following.get(a).add(b); }
  unfollow(a, b) { this.following.get(a)?.delete(b); }
}
```

#### 🧪 Walkthrough
Post tweets with increasing timestamps; getNewsFeed merges and returns the 10 newest.

#### 🔁 Variations & Follow-ups
- Optimize by heaping only each user's latest tweet pointer (true k-way merge).

---

### 7. Merge K Sorted Lists
**Difficulty:** Hard · **Asked at:** Amazon, Google, Meta · **LeetCode #:** 23

#### 📋 Problem Statement
Merge k sorted linked lists into one.

#### 🔍 Pattern Recognition
- "merge k sorted" → **min-heap of current heads**; pop smallest, push its next.

#### ⚡ Optimized Approach
**Complexity:** Time O(N log k), Space O(k).
```javascript
function solveOptimal(lists) {
  const minHeap = new Heap((a, b) => a.val - b.val);
  for (const node of lists) if (node) minHeap.push(node);
  const dummy = { next: null }; let tail = dummy;
  while (minHeap.size()) {
    const node = minHeap.pop();
    tail.next = node; tail = node;
    if (node.next) minHeap.push(node.next); // push the successor
  }
  return dummy.next;
}
```

#### 🧪 Walkthrough
Heap always yields the global smallest unmerged node → output is sorted.

#### 🔁 Variations & Follow-ups
- Divide & conquer pairwise merge is the heap-free alternative (folder 08).

---

### 8. Reorganize String
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 767

#### 📋 Problem Statement
Rearrange a string so no two adjacent characters are equal, or return "" if impossible.

#### 🔍 Pattern Recognition
- "no two adjacent equal, use most frequent first" → **max-heap by frequency**, place + hold back the last used.

#### ⚡ Optimized Approach
**Key Insight:** greedily append the most frequent character that isn't the previous one; release the held-back char after placing the next.
**Complexity:** Time O(n log 26), Space O(26).
```javascript
function solveOptimal(s) {
  const count = new Map();
  for (const c of s) count.set(c, (count.get(c) || 0) + 1);
  const maxHeap = new Heap((a, b) => b[1] - a[1]); // [char, count]
  for (const e of count) maxHeap.push(e);
  let res = '', prev = null;
  while (maxHeap.size()) {
    const [ch, cnt] = maxHeap.pop();
    res += ch;
    if (prev && prev[1] > 0) maxHeap.push(prev); // re-add the previously used char
    prev = [ch, cnt - 1];
  }
  return res.length === s.length ? res : ""; // impossible if a char was over half
}
```

#### 🧪 Walkthrough
`"aab"` → "aba". `"aaab"` → "" (impossible: 3 a's can't be separated).

#### 🔁 Variations & Follow-ups
- Distant Barcodes (LC 1054), Rearrange k apart (LC 358) use the same hold-back technique.

➡️ Next: [03 · Advanced & Extras](./03-advanced-and-extras.md)
