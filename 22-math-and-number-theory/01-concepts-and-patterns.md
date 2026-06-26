# Math & Number Theory — Concepts & Patterns

## 🧭 What is this topic?

This bucket covers the **mathematical tricks** interviewers slip into coding problems: digit
manipulation, primes, GCD/LCM, modular arithmetic, fast exponentiation, combinatorics, and overflow
handling. These rarely need heavy theory — they need you to **spot the formula or identity** that
collapses an O(n) loop into O(log n) or O(1).

```javascript
gcd(12, 18);        // 6   (Euclid)
Math.pow(2, 10);    // 1024 (but write your own fast power for big exponents/mod)
isPrime(97);        // true
```

---

## 🖥️ How it works in memory

Math problems mostly use **O(1) variables** (no big data structures). The "memory" insight is about
**number representation and overflow**:

```
JS numbers are 64-bit floats (IEEE 754):
  - Safe integer range: ±(2^53 − 1) = ±9,007,199,254,740,991  (Number.MAX_SAFE_INTEGER)
  - Beyond that, integers lose precision silently!
  - Bitwise ops truncate to 32-bit signed.

For exact big integers (factorials, large products, big mod): use BigInt (123n).

Modular arithmetic keeps numbers small:
  (a * b) % m   — but a*b may overflow first; with BigInt it's exact.
  (a + b) % m = ((a % m) + (b % m)) % m
  (a * b) % m = ((a % m) * (b % m)) % m
```

**Why this matters:** the most common "math bug" in interviews is **silent overflow** — a factorial
or product exceeding `MAX_SAFE_INTEGER`. Recognizing when to use modular arithmetic or BigInt is the
core skill.

---

## ⚙️ Core Operations & Complexity

| Operation | Approach | Time |
|-----------|----------|------|
| GCD | Euclidean algorithm | O(log min(a,b)) |
| LCM | `a / gcd(a,b) * b` | O(log) |
| Primality test (one number) | trial division to √n | O(√n) |
| All primes ≤ n | Sieve of Eratosthenes | O(n log log n) |
| Fast exponentiation `a^b` | square-and-multiply | O(log b) |
| Modular exponentiation | fast power with `% m` | O(log b) |
| Digit count / reverse | repeated `%10`, `/10` | O(digits) |
| Combinations C(n,k) | Pascal / multiplicative | O(k) or O(n) |

---

## 🍎 Analogy

Math tricks are like **knowing a shortcut formula on a test** instead of brute-forcing. Computing
`2^1000` by multiplying 1000 times is the long way; **fast exponentiation** squares repeatedly
(2→4→16→256…) to do it in ~10 steps — like doubling a folded paper to reach the moon's thickness in
~42 folds. GCD by Euclid is repeatedly "taking the remainder," shrinking the problem fast, like
measuring a long board with a shorter one and recursing on the leftover.

---

## 🔍 Pattern Recognition — When to Use This

### Trigger words & phrases
- "**palindrome number**", "reverse digits", "digit sum" → **digit manipulation**.
- "**prime**", "count primes", "factors" → trial division / **sieve**.
- "**gcd / lcm**", "simplify fraction", "common divisor" → **Euclid**.
- "**x^n**", "modular power", "huge exponent" → **fast exponentiation**.
- "**number of ways / combinations**" → **combinatorics** (Pascal, formula).
- "**trailing zeroes of n!**", "factors of 5" → counting prime factors.
- "**overflow**", "answer mod 10⁹+7" → **modular arithmetic / BigInt**.

### Problem shape signals
- The answer follows a **closed-form formula** or a known number-theory identity.
- A naive loop is O(n) but a formula makes it O(log n) or O(1).
- Large numbers → overflow concerns → mod or BigInt.

### Decision flowchart
```mermaid
flowchart TD
    A[Math-flavored problem] --> B{Working with digits of a number?}
    B -->|Yes| C[Digit extraction: %10, /10]
    B -->|No| D{Primes / divisors / factors?}
    D -->|One number| E[Trial division to sqrt(n)]
    D -->|Many up to n| F[Sieve of Eratosthenes]
    A --> G{GCD / LCM / fractions?}
    G -->|Yes| H[Euclidean algorithm]
    A --> I{Exponentiation, possibly mod?}
    I -->|Yes| J[Fast (modular) exponentiation]
    A --> K{Counting/combinations?}
    K -->|Yes| L[Combinatorics + modular arithmetic]
```

---

## 🧩 Core Patterns in This Topic

### 1. Digit Manipulation
- **When:** reverse/sum digits, palindrome number, count digits.
- **Idea:** `digit = n % 10; n = Math.floor(n / 10)`.

### 2. GCD / LCM (Euclid)
- **When:** common divisors, fraction reduction, cycle lengths.
```javascript
const gcd = (a, b) => b === 0 ? a : gcd(b, a % b);
const lcm = (a, b) => a / gcd(a, b) * b;
```

### 3. Primes (trial division + sieve)
- **When:** is-prime, count primes, prime factorization.

### 4. Fast (Modular) Exponentiation
- **When:** `x^n`, `x^n % m`, huge exponents.
```javascript
function power(base, exp) {
  let result = 1;
  while (exp > 0) {
    if (exp & 1) result *= base;   // multiply when the bit is set
    base *= base;                   // square the base
    exp >>= 1;
  }
  return result;
}
```

### 5. Counting Factors / Trailing Zeroes
- **When:** factorial trailing zeroes (count 5s), divisor counts.

### 6. Combinatorics
- **When:** unique paths, "number of ways," Catalan numbers. Pascal's triangle or multiplicative formula, with modular inverse if mod is involved.

---

## 🔧 JavaScript Implementation

```javascript
// --- Euclidean GCD ---
function gcd(a, b) { while (b) { [a, b] = [b, a % b]; } return a; }

// --- Primality test: trial division to sqrt(n) ---
function isPrime(n) {
  if (n < 2) return false;
  if (n < 4) return true;            // 2, 3
  if (n % 2 === 0) return false;
  for (let i = 3; i * i <= n; i += 2) // only odd divisors up to sqrt(n)
    if (n % i === 0) return false;
  return true;
}

// --- Sieve of Eratosthenes: all primes ≤ n ---
function sieve(n) {
  const isComposite = new Array(n + 1).fill(false);
  const primes = [];
  for (let i = 2; i <= n; i++) {
    if (!isComposite[i]) {
      primes.push(i);
      for (let j = i * i; j <= n; j += i) isComposite[j] = true; // mark multiples
    }
  }
  return primes;
}

// --- Modular exponentiation (avoids overflow with BigInt) ---
function modPow(base, exp, mod) {
  base = BigInt(base) % BigInt(mod);
  let result = 1n; exp = BigInt(exp); mod = BigInt(mod);
  while (exp > 0n) {
    if (exp & 1n) result = (result * base) % mod;
    base = (base * base) % mod;
    exp >>= 1n;
  }
  return Number(result);
}
```

---

## ⚠️ Common Mistakes & Pitfalls

1. **Silent integer overflow.** Products/factorials beyond `2⁵³−1` lose precision. Use **BigInt** or
   work **modulo 10⁹+7** as the problem usually requires.

2. **Negative modulo.** In JS, `-7 % 3 === -1`. For a non-negative remainder use `((x % m) + m) % m`.

3. **Trial division past √n.** Only check divisors up to `√n` (and skip evens after 2) — going to n is
   wastefully O(n).

4. **`Math.pow` for big/mod exponents.** It's float-based and overflows/loses precision. Write fast
   modular exponentiation.

5. **Floating-point comparisons.** `0.1 + 0.2 !== 0.3`. Avoid float equality; use integer math or an
   epsilon.

6. **Off-by-one in digit loops / forgetting n=0** (e.g., reversing 0, or `n` with trailing zeros).

---

## 🔗 How This Connects to Other Topics

- **Bit Manipulation** — parity, powers of two, fast exponentiation via bits (folder 21).
- **Binary Search** — "binary search on the answer" often pairs with math feasibility (folder 12).
- **DP** — combinatorial counting (unique paths) overlaps with DP (folder 19).
- **Hashing** — Rabin-Karp rolling hash uses modular arithmetic (folder 03).

---

## 📚 Prerequisites

- [How Memory Works](../01-foundations/01-how-memory-works.md) — number representation & overflow.
- [Bit Manipulation](../21-bit-manipulation/01-concepts-and-patterns.md) — fast exponentiation bits.
- [Time Complexity](../01-foundations/02-time-complexity.md).

➡️ Practice: [02 · Interview Questions](./02-interview-questions.md)
