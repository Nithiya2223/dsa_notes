# HashMaps & Sets — Advanced Topics & Extras

## 🚀 Advanced Patterns

### 1. Prefix Sum + HashMap (subarray problems)
The combination that solves "subarray sum equals k," "longest subarray with sum k," "subarray
divisible by k," "contiguous array with equal 0s/1s." Store prefix sums (or `prefix % k`) and their
counts/first index. Full treatment in folder 07.

### 2. Two-way mapping (bijection)
Word Pattern, Isomorphic Strings — enforce 1:1 by maintaining maps in *both* directions.

### 3. Rolling hash (Rabin–Karp)
A map of substring hashes to detect repeated substrings in O(n) (folder 03 advanced).

### 4. Frequency map + heap / bucket
Top-K problems: count, then either a size-k heap (O(n log k)) or bucket by frequency (O(n)).

### 5. Map of last-seen index (sliding window)
"Longest substring without repeating," "contains duplicate within distance k" — store the most
recent index of each element to shrink a window in O(1).

### 6. Composite / tuple keys
When you must key by more than one value (e.g., `(row, col)` or `(num, count)`), serialize to a
string `` `${r},${c}` `` or use a nested map. Remember: object keys in a `Map` are by reference.

```javascript
const seen = new Set();
seen.add(`${r},${c}`);            // composite key as a string
if (seen.has(`${r},${c}`)) { /* visited */ }
```

---

## 🧠 Edge Cases to Always Check

- **Empty input** → return early; `new Set([]).size === 0`.
- **All identical** → frequency map has one entry with count n.
- **Negative numbers / zero** → fine for maps, but **break sliding-window** sum assumptions (use prefix+map).
- **Duplicate keys** when building a value-map → decide keep-first vs keep-last.
- **Object/array keys** → `Map` keys by reference; structurally equal objects are different keys.
- **`"__proto__"`, `"constructor"`, numeric-string keys** → use `Map`, not a plain object, to avoid collisions.
- **Hash collisions / adversarial input** → mention O(n) worst case if asked.

---

## 🔗 Hybrid Problems

1. **Subarray Sum Equals K** = HashMap + Prefix Sum (folder 07).
2. **Longest Substring Without Repeating** = HashMap + Sliding Window (folder 06).
3. **Top K Frequent** = HashMap + Heap / Bucket sort (folder 16).
4. **LRU Cache** = HashMap + Doubly Linked List for O(1) get/put (folder 08).
5. **Clone Graph** = HashMap (old node → new node) + BFS/DFS (folder 18).
6. **Two Sum on a BST / array** = HashSet + traversal.

---

## 🎯 Google / Meta / Amazon Specific Patterns

- **Google:** Longest Consecutive Sequence, First Missing Positive (expects the O(1)-space trick), and "design"-flavored map problems. They probe worst-case hashing and collision handling.
- **Meta:** Two Sum, Group Anagrams, Subarray Sum Equals K, Top K Frequent — fast and clean, with follow-ups (k-sum, streaming top-k).
- **Amazon:** Design HashMap, LRU Cache (map + list), frequency/counting problems. Values complexity discussion and choosing `Map` vs object correctly.

---

## ⏱️ Time Management in Interviews

- **Clarify (1 min):** value range (enables array-as-map), are keys strings or objects, is O(n) space acceptable.
- **State the leverage:** "I'm re-searching the array → replace with an O(1) map lookup → O(n²)→O(n)."
- **Code (5–10 min):** prefer `Map`/`Set` over objects unless keys are guaranteed small strings.
- **Test:** empty, duplicates, negatives.

**Say out loud:** "I'll trade O(n) space for O(1) lookups using a hashmap — the constraints allow it."

---

## 📝 Template to Memorize

**Frequency map + complement/seen logic** — the workhorse:
```javascript
const map = new Map();
for (let i = 0; i < arr.length; i++) {
  // 1) USE what we've seen so far:
  if (map.has(target - arr[i])) { /* found a pair */ }
  // 2) RECORD current element (count or index):
  map.set(arr[i], (map.get(arr[i]) || 0) + 1); // or map.set(arr[i], i)
}
```

---

## 🔄 Similar Topics — How to Distinguish

| Situation | Use | Not | Because |
|-----------|-----|-----|---------|
| just membership / dedup | **Set** | Map | no value needed |
| counts / frequencies | **Map (k→count)** | Set | you need the tally |
| subarray sum = k, **negatives present** | **prefix sum + Map** | sliding window | window monotonicity breaks with negatives |
| subarray sum/len, **positives only** | **sliding window** | prefix+map | window is simpler & O(1) space |
| keys are objects/tuples | **Map** or serialized string key | plain object | objects stringify to `[object Object]` |
| small integer keys (0..k) | **array as map** | Map | array indexing is faster, O(1) space if k small |

> Rule: **membership → Set; counting → Map; subarray-sum with negatives → prefix+Map; small int keys → plain array.**

➡️ Next module: [05 · Two Pointers](../05-two-pointers/01-concepts-and-patterns.md)
