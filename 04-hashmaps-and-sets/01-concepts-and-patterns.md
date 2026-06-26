# HashMaps & Sets — Concepts & Patterns

## 🧭 What is a HashMap / Set?

A **HashMap** (JS `Map` / plain object) stores **key → value** pairs with **average O(1)** insert,
lookup, and delete. A **HashSet** (JS `Set`) is a HashMap that only stores keys (membership, no
values). They are the single most powerful tool for turning O(n²) "did I see this before?" scans
into O(n).

```javascript
const map = new Map();
map.set("a", 1); map.get("a"); // 1
map.has("a");                  // true
const set = new Set([1, 2, 2]); // {1, 2}
set.has(2);                     // true
```

---

## 🖥️ How it works in memory

A hash table is a **backing array of "buckets."** A **hash function** turns a key into a number,
which (mod array size) gives the bucket index. The value is stored there.

```
key "cat" --hash--> 90832 --% 8--> bucket 0
key "dog" --hash--> 12747 --% 8--> bucket 3

  buckets (array)
  0: [ ("cat", 1) ]
  1: []
  2: []
  3: [ ("dog", 2) ]
  ...
```

**Why O(1) average:** computing the hash and jumping to the bucket is constant time — just like
array indexing. You don't scan; you *compute where it should be*.

**Collisions** (two keys → same bucket) are handled by **chaining** (a list per bucket) or **open
addressing**. If many keys collide, a bucket degrades to a list → **O(n) worst case**. Good hash
functions + resizing (keeping the load factor low) keep this rare, so we say **O(1) average**.

```
Collision (chaining):
  3: [ ("dog", 2) -> ("god", 5) ]   // both hashed to bucket 3; scanned linearly
```

When the table gets too full (load factor high), it **resizes** and **rehashes** everything — an
O(n) operation amortized across many inserts, like a dynamic array.

---

## ⚙️ Core Operations & Complexity

| Operation | Average | Worst | Why |
|-----------|---------|-------|-----|
| Insert `set` | O(1) | O(n) | Hash → bucket; worst case all collide |
| Lookup `get`/`has` | O(1) | O(n) | Hash → bucket → scan chain (usually length ~1) |
| Delete | O(1) | O(n) | Hash → bucket → remove |
| Iterate all | O(n) | O(n) | Visit every entry |
| Space | O(n) | O(n) | Stores all entries + bucket overhead |

> The **worst case O(n)** essentially never appears in interviews with normal data, but mention it
> when asked "what if the hash function is adversarial?"

---

## 🍎 Analogy

A hashmap is a **coat-check counter**. You hand over your coat (value); the attendant computes a
ticket number from your name (hash) and hangs the coat on the numbered hook (bucket). To retrieve
it, you give your name again, they recompute the same number, and grab it instantly — no searching
through every coat. If two names map to the same hook (collision), a few coats share a hook and the
attendant checks those few.

---

## 🔍 Pattern Recognition — When to Use This

### Trigger words & phrases
- "have I seen…", "does X exist", "count occurrences / frequency" → **HashMap/Set**.
- "two/three elements that sum to…" → **HashMap** (complement lookup).
- "first unique / most frequent / top k frequent" → **frequency map**.
- "group by / categorize" → **HashMap keyed by a canonical form**.
- "longest consecutive / contiguous with sum k" → **HashSet / prefix-sum + map**.
- "deduplicate" → **HashSet**.
- "O(1) average lookups required" → **HashMap**.

### Problem shape signals
- You catch yourself wanting to **search the array again** inside a loop → replace with O(1) lookup.
- You need to **remember something about elements you've already passed**.
- You need **counts** or **grouping**.

### Decision flowchart
```mermaid
flowchart TD
    A[Problem] --> B{Need to remember 'seen' items or counts?}
    B -->|No| Z[Probably not a hashmap problem]
    B -->|Yes| C{Need values or just membership?}
    C -->|Just membership/dedup| D[HashSet]
    C -->|Counts| E[HashMap: key → count]
    C -->|Map to index/object| F[HashMap: key → value]
    E --> G{Top-K / most frequent?}
    G -->|Yes| H[Frequency map + heap or bucket sort]
    F --> I{Pair/triple sum target?}
    I -->|Yes| J[Store complements / seen values]
```

---

## 🧩 Core Patterns in This Topic

### 1. Seen-Set (membership / dedup)
- **When:** "exists?", "duplicate?", "visited?".
- **Template:** `if (seen.has(x)) ...; seen.add(x);`

### 2. Frequency Map (counting)
- **When:** anagrams, most/least frequent, "appears more than k times".
- **Template:**
  ```javascript
  const freq = new Map();
  for (const x of arr) freq.set(x, (freq.get(x) || 0) + 1);
  ```

### 3. Complement Lookup (pair/sum)
- **When:** Two Sum and relatives.
- **Template:** store each value; for each `x`, check for `target - x`.

### 4. Index Map (remember positions)
- **When:** "indices of…", "distance between duplicates".
- **Template:** `map.set(value, index)`.

### 5. Group-By Canonical Key
- **When:** group anagrams, categorize by some signature.
- **Template:** `key = canonicalize(item); groups.get(key).push(item)`.

### 6. Prefix-Sum + Map (subarray sum)
- **When:** "count/length of subarrays with sum k" (with negatives). Covered in folder 07.

---

## 🔧 JavaScript Implementation (a HashMap from scratch)

```javascript
// Educational hash map with chaining — shows what Map does internally.
class MyHashMap {
  constructor(size = 16) {
    this.buckets = Array.from({ length: size }, () => []); // each bucket is a list
    this.size = size;
    this.count = 0;
  }

  _hash(key) {                       // turn a string key into a bucket index
    let h = 0;
    const s = String(key);
    for (let i = 0; i < s.length; i++) h = (h * 31 + s.charCodeAt(i)) >>> 0; // 31 = common multiplier
    return h % this.size;
  }

  set(key, value) {
    const idx = this._hash(key);
    const bucket = this.buckets[idx];
    for (const pair of bucket) {     // update if key already present
      if (pair[0] === key) { pair[1] = value; return; }
    }
    bucket.push([key, value]);       // else append (collision → chain)
    this.count++;
    if (this.count / this.size > 0.75) this._resize(); // keep load factor low
  }

  get(key) {
    const bucket = this.buckets[this._hash(key)];
    for (const [k, v] of bucket) if (k === key) return v;
    return undefined;
  }

  has(key) { return this.get(key) !== undefined; }

  delete(key) {
    const bucket = this.buckets[this._hash(key)];
    const i = bucket.findIndex(([k]) => k === key);
    if (i !== -1) { bucket.splice(i, 1); this.count--; return true; }
    return false;
  }

  _resize() {                        // double size and rehash everything (amortized O(1) per op)
    const old = this.buckets.flat();
    this.size *= 2;
    this.buckets = Array.from({ length: this.size }, () => []);
    this.count = 0;
    for (const [k, v] of old) this.set(k, v);
  }
}
```

---

## ⚠️ Common Mistakes & Pitfalls

1. **Using a plain object for non-string keys.** Object keys are coerced to strings — `obj[1]` and
   `obj["1"]` collide; `obj[{}]` becomes `"[object Object]"`. Use a **`Map`** for non-string or object keys.

2. **`(freq[x] || 0) + 1` with objects vs Map.** With objects, numeric keys silently stringify. With
   `Map`, use `map.get(x) || 0`. Prefer `Map` to avoid surprises and prototype-key collisions (`"__proto__"`, `"constructor"`).

3. **Iterating order assumptions.** `Map` preserves insertion order; plain objects mostly do but
   integer-like keys get reordered. Don't rely on object key order for numeric keys.

4. **Mutable objects as keys.** A `Map` keys objects by reference, not value — two structurally
   equal objects are different keys. For value-based keys, serialize (e.g., `JSON.stringify` or a tuple string).

5. **Forgetting `.size` vs `.length`.** `Map`/`Set` use `.size`; arrays use `.length`.

6. **Counting then mutating during iteration.** Don't add/remove map entries while iterating it.

---

## 🔗 How This Connects to Other Topics

- **Arrays/Strings** — frequency counts power anagrams, dedup, Two Sum.
- **Sliding Window** — a map tracks the window's character/element counts (folder 06).
- **Prefix Sum** — map of prefix sums → subarray-sum-equals-k (folder 07).
- **Graphs** — adjacency lists are maps; `visited` is a set (folder 18).
- **Heaps** — frequency map + heap = Top K Frequent (folder 16).
- **Tries** — alternative to a hashmap for prefix queries (folder 17).

---

## 📚 Prerequisites

- [Arrays — Concepts & Patterns](../02-arrays/01-concepts-and-patterns.md).
- [How Memory Works](../01-foundations/01-how-memory-works.md) — references and how keys/values are stored.
- [Time Complexity](../01-foundations/02-time-complexity.md) — average vs worst case.

➡️ Practice: [02 · Interview Questions](./02-interview-questions.md)
