# Math & Number Theory — Interview Questions

## 📊 Problem Difficulty Map

| # | Problem | Difficulty | Companies | Pattern Used |
|---|---------|------------|-----------|--------------|
| 1 | Palindrome Number | Easy | Amazon, Bloomberg | Digit reversal |
| 2 | Plus One | Easy | Amazon, Google | Digit carry |
| 3 | Pow(x, n) | Medium | Amazon, Meta | Fast exponentiation |
| 4 | Multiply Strings | Medium | Amazon, Meta | Grade-school multiply |
| 5 | Factorial Trailing Zeroes | Medium | Amazon, Bloomberg | Count factors of 5 |
| 6 | Excel Sheet Column Number | Easy | Amazon, Microsoft | Base-26 conversion |

---

## Problems

---

### 1. Palindrome Number
**Difficulty:** Easy · **Asked at:** Amazon, Bloomberg · **LeetCode #:** 9

#### 📋 Problem Statement
Is the integer a palindrome? Negative numbers are not. Solve without converting to a string (follow-up).

#### 🔍 Pattern Recognition
- "palindrome number, no string" → reverse **half** the digits and compare.

#### ⚡ Optimized Approach — Time O(log₁₀ n), Space O(1)
**Key Insight:** reverse only the second half; stop when reversed ≥ remaining.
```javascript
function solveOptimal(x) {
  if (x < 0 || (x % 10 === 0 && x !== 0)) return false; // negatives / trailing zero
  let rev = 0;
  while (x > rev) {
    rev = rev * 10 + (x % 10); // build reversed half
    x = Math.floor(x / 10);
  }
  return x === rev || x === Math.floor(rev / 10); // even / odd digit count
}
```

#### 🧪 Walkthrough
`121` → x=12, rev=1 → x=1, rev=12 → x === floor(12/10)=1 → true.

#### 🔁 Variations & Follow-ups
- String reverse is simpler but the half-reversal avoids overflow and extra space.

---

### 2. Plus One
**Difficulty:** Easy · **Asked at:** Amazon, Google · **LeetCode #:** 66

#### 📋 Problem Statement
Add one to a number represented as a digit array.

#### 🔍 Pattern Recognition
- "increment a digit array" → propagate **carry** from the last digit.

#### ⚡ Optimized Approach — Time O(n), Space O(1)
```javascript
function solveOptimal(digits) {
  for (let i = digits.length - 1; i >= 0; i--) {
    if (digits[i] < 9) { digits[i]++; return digits; } // no carry → done
    digits[i] = 0;                                      // carry over
  }
  return [1, ...digits];                                // all 9s → prepend 1
}
```

#### 🧪 Walkthrough
`[1,2,9]` → 9→0 carry, 2→3 → `[1,3,0]`. `[9,9]` → `[1,0,0]`.

#### 🔁 Variations & Follow-ups
- Add two digit arrays uses the same carry logic.

---

### 3. Pow(x, n)
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 50

#### 📋 Problem Statement
Compute `x^n` (n can be negative).

#### 🔍 Pattern Recognition
- "exponentiation efficiently" → **fast exponentiation** (square-and-multiply), O(log n).

#### 🐌 Brute Force
Multiply n times → O(n), too slow for large n.

#### ⚡ Optimized Approach — Time O(log n), Space O(1)
```javascript
function solveOptimal(x, n) {
  let N = n;
  if (N < 0) { x = 1 / x; N = -N; }   // negative exponent → reciprocal
  let result = 1;
  while (N > 0) {
    if (N & 1) result *= x;            // odd bit → multiply
    x *= x;                            // square the base
    N = Math.floor(N / 2);
  }
  return result;
}
```

#### 🧪 Walkthrough
`pow(2, 10)`: squares 2→4→16→256→65536; multiplies at set bits → **1024**.

#### 🔁 Variations & Follow-ups
- Modular version (`% m`) for crypto/competitive; careful with `n = -2³¹` (use a wider type).

---

### 4. Multiply Strings
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 43

#### 📋 Problem Statement
Multiply two non-negative numbers given as strings, without BigInt.

#### 🔍 Pattern Recognition
- "multiply huge numbers as strings" → **grade-school multiplication** into a digit array.

#### ⚡ Optimized Approach — Time O(m·n), Space O(m+n)
**Key Insight:** digit i of num1 × digit j of num2 contributes to positions i+j and i+j+1.
```javascript
function solveOptimal(num1, num2) {
  if (num1 === '0' || num2 === '0') return '0';
  const m = num1.length, n = num2.length;
  const res = new Array(m + n).fill(0);
  for (let i = m - 1; i >= 0; i--) {
    for (let j = n - 1; j >= 0; j--) {
      const mul = (num1.charCodeAt(i) - 48) * (num2.charCodeAt(j) - 48);
      const p1 = i + j, p2 = i + j + 1;
      const sum = mul + res[p2];
      res[p2] = sum % 10;
      res[p1] += Math.floor(sum / 10);   // carry
    }
  }
  return res.join('').replace(/^0+/, ''); // strip leading zeros
}
```

#### 🧪 Walkthrough
`"12" × "34"` → positions accumulate to 408.

#### 🔁 Variations & Follow-ups
- This is exactly how BigInt multiplication works under the hood.

---

### 5. Factorial Trailing Zeroes
**Difficulty:** Medium · **Asked at:** Amazon, Bloomberg · **LeetCode #:** 172

#### 📋 Problem Statement
Count trailing zeroes in n!.

#### 🔍 Pattern Recognition
- "trailing zeroes of a factorial" → count factors of **5** (2s are plentiful). Each multiple of 5, 25, 125… adds one.

#### ⚡ Optimized Approach — Time O(log₅ n), Space O(1)
```javascript
function solveOptimal(n) {
  let count = 0;
  for (let p = 5; p <= n; p *= 5) count += Math.floor(n / p); // n/5 + n/25 + n/125 + ...
  return count;
}
```

#### 🧪 Walkthrough
`n=25` → 25/5 + 25/25 = 5 + 1 = **6**.

#### 🔁 Variations & Follow-ups
- The number of 5s is the bottleneck because 2s are more abundant.

---

### 6. Excel Sheet Column Number
**Difficulty:** Easy · **Asked at:** Amazon, Microsoft · **LeetCode #:** 171

#### 📋 Problem Statement
Convert an Excel column title (A, B, …, Z, AA, AB, …) to its number.

#### 🔍 Pattern Recognition
- "letters to number, A=1..Z=26" → **base-26** conversion (1-indexed, no zero digit).

#### ⚡ Optimized Approach — Time O(n), Space O(1)
```javascript
function solveOptimal(columnTitle) {
  let result = 0;
  for (const ch of columnTitle)
    result = result * 26 + (ch.charCodeAt(0) - 64); // 'A' = 65 → 1
  return result;
}
```

#### 🧪 Walkthrough
`"AB"` → 1*26 + 2 = **28**.

#### 🔁 Variations & Follow-ups
- Reverse (number → title) is base-26 but bijective (subtract 1 each step).

➡️ Next: [03 · Advanced & Extras](./03-advanced-and-extras.md)
