# Bit Manipulation — Concepts & Patterns

## 🧭 What is Bit Manipulation?

**Bit manipulation** operates directly on the binary representation of integers using bitwise
operators. It enables O(1) tricks (check/set/clear a bit, swap without a temp, detect powers of two)
and compact state representation (bitmasks). In interviews it shows up as standalone puzzles (Single
Number, Counting Bits) and as a tool inside DP/sets (bitmask DP).

```javascript
5 & 3;   // 1   (AND)    101 & 011 = 001
5 | 3;   // 7   (OR)     101 | 011 = 111
5 ^ 3;   // 6   (XOR)    101 ^ 011 = 110
~5;      // -6  (NOT)    flips all bits (two's complement)
5 << 1;  // 10  (left shift, ×2)
5 >> 1;  // 2   (right shift, ÷2 floor)
5 >>> 1; // 2   (unsigned right shift)
```

---

## 🖥️ How it works in memory

Integers are stored in binary using **two's complement** (the top bit is the sign). Bitwise ops act
on each bit independently in a single CPU instruction → **O(1)**.

```
 5  = 0000...0101
 3  = 0000...0011
 ----------------- AND (&): 1 only where BOTH are 1
       0000...0001 = 1
       OR  (|): 1 where EITHER is 1            → 0111 = 7
       XOR (^): 1 where bits DIFFER            → 0110 = 6
       NOT (~): flips every bit (two's comp)   → ~5 = -6

XOR identities (the secret weapon):
  x ^ 0 = x          x ^ x = 0          XOR is its own inverse
  a ^ b ^ a = b      → pairs cancel; the lone element survives
```

> ⚠️ **JS gotcha:** bitwise operators coerce operands to **32-bit signed** integers. Numbers above
> 2³¹−1 wrap/lose bits. For 64-bit bit tricks, use **BigInt** (`5n & 3n`). `>>>` is the only unsigned
> shift.

---

## ⚙️ Core Operations & Complexity

| Operation | Expression | Notes |
|-----------|-----------|-------|
| Get bit i | `(x >> i) & 1` | 1 if set |
| Set bit i | `x \| (1 << i)` | force to 1 |
| Clear bit i | `x & ~(1 << i)` | force to 0 |
| Toggle bit i | `x ^ (1 << i)` | flip |
| Lowest set bit | `x & -x` | isolates rightmost 1 |
| Clear lowest set bit | `x & (x - 1)` | drops rightmost 1 |
| Is power of two | `x > 0 && (x & (x-1)) === 0` | only one bit set |
| Count set bits | Brian Kernighan: `while(x){x&=x-1; cnt++}` | O(#set bits) |
| Check even/odd | `x & 1` | 0 even, 1 odd |
| Multiply/divide by 2 | `x << k` / `x >> k` | shifts |

All of the above are **O(1)** (or O(bits) for counting), **O(1)** space.

---

## 🍎 Analogy

Think of an integer as a **row of light switches** (bits), each on (1) or off (0). Bitwise ops are
flipping/checking many switches **at once** in a single motion: AND keeps switches on only where both
rows are on; XOR flips a switch wherever the two rows disagree. A **bitmask** is using that row of
switches to represent which members of a set are "present" — perfect for tracking subsets compactly.

---

## 🔍 Pattern Recognition — When to Use This

### Trigger words & phrases
- "**single / unique** number where others appear twice/thrice" → **XOR** tricks.
- "**count bits / number of 1s / hamming weight**" → bit counting.
- "**without using + / -**" (add via bits) → XOR + carry.
- "**power of two/four**" → single-bit check.
- "**subset / mask / state of ≤ 20 items**" → **bitmask** (often with DP).
- "**reverse bits / swap / toggle**" → direct bit ops.
- "**missing number** in [0..n]" → XOR or sum.

### Problem shape signals
- Values relate to their **binary structure** (parity, set bits, XOR cancellation).
- You need a compact representation of a **small set's state** (n ≤ ~20).
- Constraints demand **O(1) space** where hashing would be O(n).

### Decision flowchart
```mermaid
flowchart TD
    A[Problem] --> B{Pairs cancel / find the unique element?}
    B -->|Yes| C[XOR all elements]
    B -->|No| D{Count/inspect individual bits?}
    D -->|Yes| E[Bit counting / shifts / masks]
    D -->|No| F{Represent a subset/state of ≤ ~20 items?}
    F -->|Yes| G[Bitmask (often + DP)]
    F -->|No| H{Arithmetic without +/- or detect power of two?}
    H -->|Yes| I[XOR+carry / x & (x-1) tricks]
    H -->|No| Z[Bit tricks probably not the core idea]
```

---

## 🧩 Core Patterns in This Topic

### 1. XOR Cancellation
- **When:** find the single non-duplicated element; missing number; swap without temp.
- **Idea:** `x ^ x = 0`, so duplicates vanish and the lone element remains.
```javascript
let res = 0;
for (const x of nums) res ^= x;  // all pairs cancel → the single number remains
```

### 2. Bit Counting
- **When:** Hamming weight, counting bits 0..n, hamming distance.
- **Idea:** Brian Kernighan (`x & (x-1)` removes the lowest set bit) or DP `bits[i] = bits[i>>1] + (i&1)`.

### 3. Bit Masking (set state)
- **When:** subsets, visited-state for ≤ 20 items, "which keys collected."
- **Idea:** bit i = membership of element i; iterate masks `0..2ⁿ-1`.

### 4. Single-Bit / Power Checks
- **When:** power of two/four, isolate lowest bit.
- **Idea:** `x & (x-1) === 0`, `x & -x`.

### 5. Bit-by-Bit Construction
- **When:** reverse bits, add two integers, build a result digit by digit.
- **Idea:** shift and OR/accumulate per bit.

### 6. Generalized counting (mod-k bits)
- **When:** "every element appears 3× except one" → count each bit position mod 3.

---

## 🔧 JavaScript Implementation (essential snippets)

```javascript
// Count set bits (Brian Kernighan) — O(#set bits)
function popcount(x) {
  let count = 0;
  while (x) { x &= x - 1; count++; }   // remove the lowest set bit each iteration
  return count;
}

// Add two integers without + or - (XOR = sum without carry, AND<<1 = carry)
function add(a, b) {
  while (b !== 0) {
    const carry = (a & b) << 1;        // bits that carry over
    a = a ^ b;                          // sum without carry
    b = carry;                          // repeat until no carry
  }
  return a;
}

// Single number when every other appears THREE times — count bits mod 3
function singleThree(nums) {
  let res = 0;
  for (let i = 0; i < 32; i++) {
    let sum = 0;
    for (const x of nums) sum += (x >> i) & 1;   // count 1s at bit i
    if (sum % 3) res |= (1 << i);                // the unique element's bit
  }
  return res | 0;                                // coerce to signed 32-bit
}

// Iterate all subsets of a set of n elements via bitmask
function allSubsets(arr) {
  const n = arr.length, res = [];
  for (let mask = 0; mask < (1 << n); mask++) {
    const subset = [];
    for (let i = 0; i < n; i++) if (mask & (1 << i)) subset.push(arr[i]);
    res.push(subset);
  }
  return res;
}
```

---

## ⚠️ Common Mistakes & Pitfalls

1. **32-bit coercion in JS.** Bitwise ops truncate to 32-bit signed. For values > 2³¹−1 or 64-bit
   masks, use **BigInt** (`1n << 40n`). `1 << 31` is negative!

2. **Signed vs unsigned shift.** `>>` keeps the sign bit (arithmetic); `>>>` is logical (zero-fill).
   Use `>>>` when treating numbers as unsigned (e.g., reversing 32 bits).

3. **Operator precedence.** `&`, `|`, `^` have **lower** precedence than `===`/`+`. `x & 1 === 0`
   parses as `x & (1 === 0)`. Parenthesize: `(x & 1) === 0`.

4. **Off-by-one in bit indices.** Bit i corresponds to `1 << i`; the value 2³¹ overflows a signed int.

5. **Assuming `~x` clears bits.** `~` flips *all* bits → `~5 = -6`. To clear bit i use `x & ~(1 << i)`.

6. **Forgetting XOR's order independence** — it's both commutative and associative, which is exactly
   why pair-cancellation works regardless of order.

---

## 🔗 How This Connects to Other Topics

- **Dynamic Programming** — bitmask DP for subset states (TSP, partition) (folder 19).
- **Backtracking** — represent "used" sets as masks (folder 11).
- **Tries** — binary tries for max-XOR (folder 17).
- **Math** — parity, powers, modular tricks (folder 22).
- **Arrays/Sets** — XOR replaces a hashset for O(1)-space dedup/missing.

---

## 📚 Prerequisites

- [How Memory Works](../01-foundations/01-how-memory-works.md) — binary representation.
- [Math & Number Theory](../22-math-and-number-theory/01-concepts-and-patterns.md) — parity, powers.

➡️ Practice: [02 · Interview Questions](./02-interview-questions.md)
