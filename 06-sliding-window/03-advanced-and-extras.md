# Sliding Window — Advanced Topics & Extras

## 🚀 Advanced Patterns

### 1. "Exactly K" via "At Most K" trick
"Number of subarrays with **exactly** k distinct" is hard directly, but easy as:
`exactly(k) = atMost(k) − atMost(k−1)`. Write a clean `atMost` window helper and subtract.
```javascript
function subarraysWithKDistinct(nums, k) {
  const atMost = (k) => {
    const count = new Map();
    let left = 0, res = 0;
    for (let right = 0; right < nums.length; right++) {
      count.set(nums[right], (count.get(nums[right]) || 0) + 1);
      while (count.size > k) {
        const lv = nums[left];
        count.set(lv, count.get(lv) - 1);
        if (count.get(lv) === 0) count.delete(lv);
        left++;
      }
      res += right - left + 1;       // # of valid subarrays ending at right
    }
    return res;
  };
  return atMost(k) - atMost(k - 1);
}
```

### 2. Window + Monotonic Deque (max/min)
Sliding Window Maximum/Minimum and "shortest subarray with sum ≥ k (with negatives)" use a deque to
maintain candidates in O(n) (folder 24).

### 3. Counting subarrays ending at each right
For "count of valid subarrays," a window often contributes `right - left + 1` subarrays per step —
a powerful counting trick (see the `atMost` helper above, and "subarrays with product < k").

### 4. Two simultaneous windows
Some problems compare an "at most k" and "at most k−1" window, or run windows from both alignments
(Substring with Concatenation of All Words runs L aligned passes).

### 5. Fixed window with incremental hashing
For substring-equality windows (find a repeated substring of length L), combine a fixed window with
a rolling hash (Rabin–Karp) for O(n).

---

## 🧠 Edge Cases to Always Check

- **Empty input / window larger than array** → return 0 or `""`.
- **k = 0** (at most 0 distinct) → empty answer.
- **All identical characters** → window spans the whole string.
- **Target unreachable** (min-length problems) → return 0, not Infinity.
- **Negative numbers in a sum window** → window is invalid technique; switch to prefix+map.
- **Single character / single element**.
- **Deleting zero-count keys** from the frequency map so `map.size` is accurate.

---

## 🔗 Hybrid Problems

1. **Longest Substring Without Repeating** = Sliding Window + HashMap (last-seen index).
2. **Minimum Window Substring** = Sliding Window + frequency Map + match counter.
3. **Sliding Window Maximum** = Sliding Window + Monotonic Deque (folder 24).
4. **Subarrays with Sum = k (negatives)** = NOT a window → Prefix Sum + HashMap (folder 07).
5. **Find All Anagrams** = Sliding Window + frequency match (folder 03).

---

## 🎯 Google / Meta / Amazon Specific Patterns

- **Google:** Sliding Window Maximum (deque), "exactly k distinct" (atMost trick), substring concatenation — expects O(n) and clean invariants.
- **Meta:** Longest Substring Without Repeating, Minimum Window Substring, Find All Anagrams — high frequency, solved fast.
- **Amazon:** Minimum Size Subarray Sum, Permutation in String, Fruit Into Baskets — practical, with edge-case probing.

---

## ⏱️ Time Management in Interviews

- **Clarify (1 min):** contiguous? fixed or variable size? values non-negative? charset size?
- **Pick the template:** fixed → add/drop; longest → shrink-while-invalid; shortest → record-while-valid.
- **Critical check out loud:** "Are values non-negative? If so the window aggregate is monotonic and a window works; if negatives, I'd switch to prefix sums + a hashmap."
- **Test:** empty, window > n, all-same, target unreachable.

---

## 📝 Template to Memorize

The **universal variable-window skeleton** (adapt the invalid/valid condition):
```javascript
let left = 0, best = 0 /* or Infinity */;
const state = new Map();              // or a sum / counters
for (let right = 0; right < arr.length; right++) {
  // 1) EXPAND: include arr[right]
  add(arr[right]);
  // 2) SHRINK while the window violates (longest) / is still valid (shortest)
  while (needToShrink()) {
    remove(arr[left]);
    left++;
  }
  // 3) RECORD the answer using window [left, right]
  best = Math.max(best, right - left + 1); // or Math.min for shortest
}
```

---

## 🔄 Similar Topics — How to Distinguish

| Problem | Sliding Window? | Use instead | Why |
|---------|-----------------|-------------|-----|
| contiguous subarray, **non-negative**, longest/shortest with sum/count condition | ✅ | — | aggregate is monotonic |
| subarray sum = exact k with **negatives** | ❌ | **prefix sum + hashmap** | window monotonicity breaks |
| max/min **within** each window of size k | ✅ + | **monotonic deque** | plain window can't track max in O(1) |
| pair/triple in **sorted** array | ❌ | **two pointers (opposite ends)** | not a contiguous-subarray problem |
| any subsequence (non-contiguous) | ❌ | **DP** | windows require contiguity |

> Rule: **contiguous + non-negative aggregate → sliding window. Negatives in a sum → prefix + map. Window extrema → add a monotonic deque. Non-contiguous → DP.**

➡️ Next module: [07 · Prefix Sum](../07-prefix-sum/01-concepts-and-patterns.md)
