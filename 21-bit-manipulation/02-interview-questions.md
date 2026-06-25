# Bit Manipulation — Interview Questions

## 📊 Problem Difficulty Map

| # | Problem | Difficulty | Companies | Pattern Used |
|---|---------|------------|-----------|--------------|
| 1 | Single Number | Easy | Amazon, Google | XOR cancellation |
| 2 | Number of 1 Bits | Easy | Amazon, Apple | Bit counting |
| 3 | Counting Bits | Easy | Amazon, Meta | DP on bits |
| 4 | Reverse Bits | Easy | Amazon, Apple | Bit-by-bit build |
| 5 | Missing Number | Easy | Amazon, Microsoft | XOR / sum |
| 6 | Sum of Two Integers | Medium | Amazon, Meta | XOR + carry |
| 7 | Reverse Integer | Medium | Amazon, Bloomberg | Digit ops + overflow |
| 8 | Power of Two | Easy | Amazon, Google | Single-bit check |

---

## Problems

---

### 1. Single Number
**Difficulty:** Easy · **Asked at:** Amazon, Google · **LeetCode #:** 136

#### 📋 Problem Statement
Every element appears twice except one. Find it in O(n) time, O(1) space.

#### 🔍 Pattern Recognition
- "all pairs except one" → **XOR everything** (pairs cancel).

#### 🐌 Brute Force
HashSet/count → O(n) time but O(n) space.

#### ⚡ Optimized Approach — Time O(n), Space O(1)
```javascript
function solveOptimal(nums) {
  let res = 0;
  for (const x of nums) res ^= x;   // x^x=0, x^0=x → lone element survives
  return res;
}
```

#### 🧪 Walkthrough
`[4,1,2,1,2]` → 4^1^2^1^2 = 4.

#### 🔁 Variations & Follow-ups
- Appears 3× except one → count bits mod 3. Two singles → partition by a differing bit (Single Number III).

---

### 2. Number of 1 Bits
**Difficulty:** Easy · **Asked at:** Amazon, Apple · **LeetCode #:** 191

#### 📋 Problem Statement
Count the set bits (Hamming weight) of an integer.

#### 🔍 Pattern Recognition
- "count 1 bits" → Brian Kernighan: `x & (x-1)` clears the lowest set bit.

#### ⚡ Optimized Approach — Time O(#set bits), Space O(1)
```javascript
function solveOptimal(n) {
  let count = 0;
  while (n !== 0) { n &= (n - 1); count++; } // drop one set bit per loop
  return count >>> 0, count;
}
```
> Note: in JS treat `n` as unsigned with `n >>>= 0` first if needed.

#### 🧪 Walkthrough
`11` (`1011`) → 1011→1010→1000→0000 = **3** bits.

#### 🔁 Variations & Follow-ups
- `(x >> i) & 1` loop over 32 bits is the simple alternative.

---

### 3. Counting Bits
**Difficulty:** Easy · **Asked at:** Amazon, Meta · **LeetCode #:** 338

#### 📋 Problem Statement
For 0..n, return an array of set-bit counts.

#### 🔍 Pattern Recognition
- "bit counts for a range" → **DP**: `bits[i] = bits[i >> 1] + (i & 1)`.

#### ⚡ Optimized Approach — Time O(n), Space O(n)
**Key Insight:** `i` has the same bits as `i/2` plus the last bit of `i`.
```javascript
function solveOptimal(n) {
  const bits = new Array(n + 1).fill(0);
  for (let i = 1; i <= n; i++) bits[i] = bits[i >> 1] + (i & 1);
  return bits;
}
```

#### 🧪 Walkthrough
n=5 → `[0,1,1,2,1,2]`.

#### 🔁 Variations & Follow-ups
- `bits[i] = bits[i & (i-1)] + 1` is an equivalent recurrence.

---

### 4. Reverse Bits
**Difficulty:** Easy · **Asked at:** Amazon, Apple · **LeetCode #:** 190

#### 📋 Problem Statement
Reverse the bits of a 32-bit unsigned integer.

#### 🔍 Pattern Recognition
- "reverse bits" → build the result **bit by bit** (shift result left, OR the next bit).

#### ⚡ Optimized Approach — Time O(32), Space O(1)
```javascript
function solveOptimal(n) {
  let result = 0;
  for (let i = 0; i < 32; i++) {
    result = (result << 1) | (n & 1); // append the current lowest bit of n
    n >>>= 1;                          // unsigned shift
  }
  return result >>> 0;                 // coerce to unsigned 32-bit
}
```

#### 🧪 Walkthrough
Reverses the 32-bit pattern end to end.

#### 🔁 Variations & Follow-ups
- `>>> 0` is essential to return an unsigned result in JS.

---

### 5. Missing Number
**Difficulty:** Easy · **Asked at:** Amazon, Microsoft · **LeetCode #:** 268

#### 📋 Problem Statement
Array of n distinct numbers from [0, n]; find the missing one.

#### 🔍 Pattern Recognition
- "one missing in a range" → **XOR** indices with values, or sum formula.

#### ⚡ Optimized Approach — Time O(n), Space O(1)
```javascript
function solveOptimal(nums) {
  let res = nums.length;                  // start with n
  for (let i = 0; i < nums.length; i++) res ^= i ^ nums[i]; // indices ^ values
  return res;                              // the unmatched index = missing number
}
```

#### 🧪 Walkthrough
`[3,0,1]` → XOR of {0,1,2,3} and {3,0,1} leaves **2**.

#### 🔁 Variations & Follow-ups
- Sum: `n*(n+1)/2 - sum(nums)` (watch overflow for large n).

---

### 6. Sum of Two Integers
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 371

#### 📋 Problem Statement
Add two integers without `+` or `-`.

#### 🔍 Pattern Recognition
- "add without +/-" → **XOR is sum-without-carry, (AND << 1) is carry**; repeat until no carry.

#### ⚡ Optimized Approach — Time O(1) (≤32 iters), Space O(1)
```javascript
function solveOptimal(a, b) {
  while (b !== 0) {
    const carry = (a & b) << 1;
    a = a ^ b;
    b = carry;
  }
  return a;
}
```

#### 🧪 Walkthrough
`2 + 3`: XOR=1 (01), carry=4 (100); next XOR=5, carry=0 → **5**.

#### 🔁 Walkthrough/Follow-ups
- Subtraction uses the same idea with two's-complement negation.

---

### 7. Reverse Integer
**Difficulty:** Medium · **Asked at:** Amazon, Bloomberg · **LeetCode #:** 7

#### 📋 Problem Statement
Reverse a signed 32-bit integer's digits; return 0 on overflow.

#### 🔍 Pattern Recognition
- "reverse digits with overflow clamp" → digit extraction + 32-bit range check.

#### ⚡ Optimized Approach — Time O(digits), Space O(1)
```javascript
function solveOptimal(x) {
  const INT_MAX = 2147483647, INT_MIN = -2147483648;
  let res = 0;
  while (x !== 0) {
    const digit = x % 10;            // JS % keeps sign
    x = (x - digit) / 10;            // avoid Math.trunc edge cases
    res = res * 10 + digit;
    if (res > INT_MAX || res < INT_MIN) return 0; // overflow
  }
  return res;
}
```

#### 🧪 Walkthrough
`123` → 321; `-123` → -321; `1534236469` → 0 (overflow).

#### 🔁 Variations & Follow-ups
- More arithmetic than bitwise, but a classic in this bucket; overflow handling is the point.

---

### 8. Power of Two
**Difficulty:** Easy · **Asked at:** Amazon, Google · **LeetCode #:** 231

#### 📋 Problem Statement
Is `n` a power of two?

#### 🔍 Pattern Recognition
- "power of two" → exactly one set bit → `n & (n-1) === 0`.

#### ⚡ Optimized Approach — Time O(1), Space O(1)
```javascript
function solveOptimal(n) {
  return n > 0 && (n & (n - 1)) === 0; // single set bit, and positive
}
```

#### 🧪 Walkthrough
`16` (`10000`) & `15` (`01111`) = 0 → true. `6` (`110`) & `5` (`101`) = `100` ≠ 0 → false.

#### 🔁 Variations & Follow-ups
- Power of four: power of two **and** the set bit at an even position (`n & 0x55555555`).

➡️ Next: [03 · Advanced & Extras](./03-advanced-and-extras.md)
