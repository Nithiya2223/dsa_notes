# Bit Manipulation — Advanced Topics & Extras

## 🚀 Advanced Patterns

### 1. Bitmask DP
Encode a subset of ≤ ~20 items as an integer; `dp[mask]` = best over that subset. Powers Traveling
Salesman, Partition to K Equal Sum Subsets, "Shortest Path Visiting All Nodes," assignment problems.
```javascript
for (let mask = 0; mask < (1 << n); mask++)
  for (let i = 0; i < n; i++)
    if (!(mask & (1 << i))) { /* transition to dp[mask | (1<<i)] */ }
```

### 2. Iterate submasks of a mask
Enumerate all subsets of a given mask in O(3ⁿ) total:
```javascript
for (let sub = mask; sub > 0; sub = (sub - 1) & mask) { /* sub is a submask */ }
```

### 3. XOR for two unique numbers (Single Number III)
XOR everything → `a ^ b`; isolate a differing bit (`x & -x`); partition the array by that bit and XOR
each group to recover `a` and `b`.

### 4. Count bits mod k (Single Number II)
When every element appears k times except one, count each bit position mod k to rebuild the unique
number. Generalizes XOR (which is mod-2).

### 5. Binary trie for max XOR
Insert numbers bit-by-bit (MSB first); greedily choose the opposite bit to maximize XOR (folder 17).

### 6. Bit tricks toolbox
`x & -x` (lowest set bit), `x & (x-1)` (clear it), `x | (x+1)` (set lowest 0), Gray code
(`i ^ (i >> 1)`), swap with XOR (`a^=b; b^=a; a^=b`), check same sign (`(a ^ b) >= 0`).

---

## 🧠 Edge Cases to Always Check

- **JS 32-bit coercion** — values > 2³¹−1 break; use **BigInt** for 64-bit masks.
- **`>>` vs `>>>`** — sign-extending vs zero-fill; use `>>>` for unsigned.
- **Negative numbers / two's complement** — `~`, sign bit, `>>> 0` to view as unsigned.
- **Operator precedence** — parenthesize `(x & 1) === 0`.
- **Empty input** for XOR-accumulation problems (returns 0).
- **Overflow** in reverse-integer / sum problems — clamp to 32-bit range.
- **n = 0** in power/lowest-bit checks.

---

## 🔗 Hybrid Problems

1. **Partition to K Equal Sum Subsets / TSP** = Bitmask + DP (folder 19).
2. **Maximum XOR of Two Numbers** = Binary Trie + bits (folder 17).
3. **Subsets** = Bitmask enumeration (alternative to backtracking) (folder 11).
4. **Single Number II/III** = bit-counting mod-k / XOR partitioning.
5. **Shortest Path Visiting All Nodes** = Bitmask + BFS (folder 18).

---

## 🎯 Google / Meta / Amazon Specific Patterns

- **Google:** Single Number II/III, Maximum XOR, bitmask DP — generalized bit counting and masks.
- **Meta:** Sum of Two Integers, Counting Bits, Single Number — concise bit reasoning.
- **Amazon:** Number of 1 Bits, Missing Number, Power of Two, Reverse Bits — fundamentals, fast.

---

## ⏱️ Time Management in Interviews

- **Clarify (1 min):** integer size (32 vs 64-bit → BigInt), signed/unsigned, value ranges.
- **Spot the XOR cancellation** for "all pairs except one" instantly.
- **Mention the 32-bit JS caveat** proactively if values are large.
- **For subset problems with n ≤ 20**, propose a bitmask.
- **Test:** zero, single element, max int, negatives.

**Say out loud:** "Since duplicates cancel under XOR, XORing the whole array leaves the unique number in O(1) space."

---

## 📝 Template to Memorize

**The bit toolkit:**
```javascript
(x >> i) & 1            // get bit i
x | (1 << i)            // set bit i
x & ~(1 << i)           // clear bit i
x ^ (1 << i)            // toggle bit i
x & -x                  // lowest set bit
x & (x - 1)             // clear lowest set bit  → loop to count bits
(n > 0) && (n & (n-1)) === 0   // power of two
let res = 0; for (const v of nums) res ^= v;    // XOR cancellation
```

**Bitmask subset iteration:** `for (let m = 0; m < (1<<n); m++) { if (m & (1<<i)) ... }`

---

## 🔄 Similar Topics — How to Distinguish

| Ask | Bit trick? | Use instead | Why |
|-----|-----------|-------------|-----|
| all pairs cancel / find unique | ✅ **XOR** | hashset | O(1) space |
| subset state of ≤ ~20 items | ✅ **bitmask** | array of booleans | compact, fast, memo key |
| many items / large n state | ❌ | **hashset/array** | mask overflows / too many states |
| general counting/frequency | ❌ | **hashmap** | bits don't help |
| parity / power-of-two / divisibility by 2^k | ✅ | modulo | bit ops are O(1) and clear |
| 64-bit masks in JS | ⚠️ | **BigInt** | 32-bit coercion breaks plain numbers |

> Rule: **pairs cancel → XOR; small-set state → bitmask (often + DP); parity/powers → single-bit checks; large/general counting → hashmap. Mind JS's 32-bit coercion.**

➡️ Next module: [22 · Math & Number Theory](../22-math-and-number-theory/01-concepts-and-patterns.md)
