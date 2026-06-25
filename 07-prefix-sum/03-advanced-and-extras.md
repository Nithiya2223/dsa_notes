# Prefix Sum — Advanced Topics & Extras

## 🚀 Advanced Patterns

### 1. Difference Array (efficient range updates)
The "inverse" of prefix sum. To apply many `add v to [l, r]` updates then read the array once:
`diff[l] += v; diff[r+1] -= v;` then prefix-sum `diff`. Turns O(updates × n) into O(updates + n).
Used in *Corporate Flight Bookings*, *Range Addition*.

### 2. 2D Difference Array
Same idea in 2D for rectangle increments — bump four corners, then 2D prefix-sum to materialize.

### 3. Prefix XOR
For "subarray with XOR = k," replace sums with XOR: `xorPrefix[j] ^ xorPrefix[i] = k`. Same hashmap
counting trick (XOR is its own inverse).

### 4. Prefix + Merge Sort (count constrained pairs)
Count of Range Sum, Reverse Pairs, Count Smaller After Self — count cross-boundary pairs during the
merge step in O(n log n).

### 5. Fenwick Tree / Binary Indexed Tree (dynamic prefix sums)
When elements **change** between queries, a Fenwick tree supports point-update + prefix-query in
O(log n) each — the upgrade path from a static prefix array.
```javascript
class Fenwick {
  constructor(n) { this.t = new Array(n + 1).fill(0); }
  update(i, delta) { for (i++; i < this.t.length; i += i & -i) this.t[i] += delta; }
  query(i) { let s = 0; for (i++; i > 0; i -= i & -i) s += this.t[i]; return s; } // prefix [0..i]
}
```

### 6. Map 0→−1 trick (balance problems)
"Longest contiguous array with equal 0s and 1s" / "equal counts": map one value to −1 and find the
longest subarray with prefix sum 0 (first-index map).

---

## 🧠 Edge Cases to Always Check

- **Empty array** → prefix is just `[0]`; all range queries handle gracefully.
- **Seed the map** with `{0: 1}` (count) or `{0: -1}` (first index) — forgetting breaks index-0 subarrays.
- **Negative numbers** — exactly when you choose prefix+map over sliding window.
- **Negative modulo** — normalize `((x % k) + k) % k`.
- **k = 0** in divisibility problems — special-case (need two consecutive zeros, etc.).
- **Integer overflow** — large cumulative sums; in JS watch `MAX_SAFE_INTEGER`, use BigInt if needed.
- **Off-by-one** in `prefix[j+1] - prefix[i]` (inclusive range).

---

## 🔗 Hybrid Problems

1. **Subarray Sum Equals K** = Prefix Sum + HashMap (folder 04).
2. **Path Sum III** = Prefix Sum + Tree DFS + backtracking (folder 14).
3. **Count of Range Sum** = Prefix Sum + Merge Sort / Divide & Conquer (folder 13).
4. **Maximum Size Subarray Sum = K** = Prefix Sum + first-index map.
5. **Range Sum Query Mutable** = Prefix concept → Fenwick / Segment Tree.
6. **Subarray XOR = K** = Prefix XOR + HashMap.

---

## 🎯 Google / Meta / Amazon Specific Patterns

- **Google:** Count of Range Sum (merge sort), 2D prefix sums, divisible-by-k variants. Expects O(n log n) for counting-pairs.
- **Meta:** Subarray Sum Equals K, Continuous Subarray Sum, Maximum Size Subarray Sum = K — the hashmap+prefix family, asked frequently.
- **Amazon:** Range Sum Query, Running Sum, Product Except Self — practical precompute problems with clean complexity discussion.

---

## ⏱️ Time Management in Interviews

- **Clarify (1 min):** static or mutable array? negatives? how many queries? 1D or 2D?
- **Decide:** many static range queries → prefix array; subarray-sum-with-negatives → prefix+map; frequent updates → Fenwick/segment tree.
- **State the cancellation insight out loud:** "Range sum = difference of two prefixes; a target subarray means I've seen `prefix − k` before."
- **Test:** empty, all negatives, index-0 subarray (validates the map seed).

---

## 📝 Template to Memorize

**Prefix + HashMap (count subarrays with sum k):**
```javascript
const seen = new Map([[0, 1]]);   // (use [[0, -1]] when you need the longest by index)
let prefix = 0, ans = 0;
for (const x of nums) {
  prefix += x;
  ans += seen.get(prefix - k) || 0;             // count earlier prefixes
  seen.set(prefix, (seen.get(prefix) || 0) + 1);
}
```

**Build + range query:**
```javascript
const pre = [0];
for (let i = 0; i < nums.length; i++) pre[i + 1] = pre[i] + nums[i];
const rangeSum = (i, j) => pre[j + 1] - pre[i]; // inclusive
```

---

## 🔄 Similar Topics — How to Distinguish

| Problem | Prefix Sum? | Use instead | Why |
|---------|-------------|-------------|-----|
| subarray sum = k, **negatives** | ✅ prefix + map | sliding window fails | non-monotonic with negatives |
| subarray sum/len, **non-negative**, longest/shortest | ⚠️ either | **sliding window** (O(1) space) | window is simpler |
| **many** range-sum queries, static array | ✅ prefix array | recompute each | precompute beats O(n) per query |
| range queries **with updates** | ❌ static prefix | **Fenwick / segment tree** | prefix can't update cheaply |
| subarray with XOR = k | ✅ **prefix XOR** + map | prefix sum | XOR replaces addition |
| count pairs within a sum range | ✅ prefix + **merge sort** | brute pairs | O(n log n) vs O(n²) |

> Rule: **range queries on static data → prefix array; subarray-sum with negatives → prefix + hashmap; updates → Fenwick/segment tree; XOR variant → prefix XOR.**

➡️ Next module: [08 · Linked Lists](../08-linked-lists/01-concepts-and-patterns.md)
