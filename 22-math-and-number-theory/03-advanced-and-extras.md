# Math & Number Theory — Advanced Topics & Extras

## 🚀 Advanced Patterns

### 1. Modular arithmetic + modular inverse
Competitive/large-answer problems want results **mod 10⁹+7**. Addition/multiplication distribute over
mod; **division** needs the **modular inverse** (Fermat's little theorem: `a^(p-2) mod p`). Essential
for combinatorics mod a prime.

### 2. Sieve variants
Beyond the basic sieve: **linear sieve** (O(n)), **smallest prime factor** sieve (fast factorization),
and **segmented sieve** (primes in a high range with limited memory).

### 3. Fast exponentiation everywhere
Square-and-multiply also computes matrix powers → **Fibonacci in O(log n)** via the
`[[1,1],[1,0]]^n` matrix, and linear-recurrence acceleration.

### 4. GCD/Extended Euclid
Extended Euclid finds `x, y` with `ax + by = gcd(a,b)` → modular inverses and solving linear
Diophantine equations. GCD also gives cycle/period lengths.

### 5. Combinatorics toolkit
Pascal's triangle (`C(n,k)=C(n-1,k-1)+C(n-1,k)`), multiplicative formula, Catalan numbers
(`C(2n,n)/(n+1)` — valid parentheses, BST counts), stars-and-bars for distributions.

### 6. Number representation tricks
Base conversion, digit DP (count numbers with a digit property ≤ N), and overflow-safe averaging
(`lo + (hi - lo)/2`).

---

## 🧠 Edge Cases to Always Check

- **Overflow** beyond `Number.MAX_SAFE_INTEGER` → BigInt or mod.
- **Negative inputs** — negative modulo (`((x%m)+m)%m`), negative exponents.
- **Zero** — `0!` = 1, `x^0` = 1, reversing 0, division by zero.
- **`n = -2³¹`** — negating overflows a 32-bit int (Pow(x,n)).
- **Floating-point** equality — never compare floats with `===`.
- **Leading zeros** in string-number outputs.
- **1 is not prime**; 2 is the only even prime.

---

## 🔗 Hybrid Problems

1. **Unique Paths** = Combinatorics `C(m+n-2, m-1)` or DP (folder 19).
2. **Count Primes** = Sieve (math) + array marking.
3. **Super Pow** = Modular fast exponentiation over a digit-array exponent.
4. **Fraction to Recurring Decimal** = Long division + hashmap to detect cycles (folder 04).
5. **Happy Number** = Digit-square sum + cycle detection (fast/slow) (folder 05).
6. **Random Pick with Weight** = Prefix sums + binary search (folders 07, 12).

---

## 🎯 Google / Meta / Amazon Specific Patterns

- **Google:** combinatorics mod p, fast exponentiation, sieve/factorization, digit DP — formula-driven with overflow care.
- **Meta:** Pow(x,n), Multiply Strings, Palindrome Number — clean arithmetic, follow-ups on overflow.
- **Amazon:** Factorial Trailing Zeroes, Plus One, Excel Column, Happy Number — practical number puzzles.

---

## ⏱️ Time Management in Interviews

- **Clarify (1 min):** integer ranges (overflow? mod required?), negatives allowed, string vs numeric input.
- **Look for a closed-form or identity** before looping — "is there a formula?"
- **Flag overflow proactively:** "This factorial overflows a JS number, so I'll use BigInt / take it mod 10⁹+7."
- **Use fast exponentiation** for any large power.
- **Test:** 0, 1, negative, max int, large input.

**Say out loud:** "Trailing zeroes come from factors of 10 = 2×5; 5s are scarcer, so I'll count factors of 5: n/5 + n/25 + ..."

---

## 📝 Template to Memorize

```javascript
// GCD (Euclid) + LCM
const gcd = (a, b) => { while (b) { [a, b] = [b, a % b]; } return a; };
const lcm = (a, b) => a / gcd(a, b) * b;

// Fast (modular) exponentiation
function modPow(base, exp, mod) {
  base %= mod; let res = 1;
  while (exp > 0) { if (exp & 1) res = res * base % mod; base = base * base % mod; exp >>= 1; }
  return res;
}

// Digit extraction loop
while (n > 0) { const d = n % 10; n = Math.floor(n / 10); /* use d */ }

// Non-negative modulo
const mod = (x, m) => ((x % m) + m) % m;
```

---

## 🔄 Similar Topics — How to Distinguish

| Ask | Math? | Use instead | Why |
|-----|-------|-------------|-----|
| closed-form / formula exists | ✅ math | DP/loop | O(1)/O(log n) beats O(n) |
| counting with overlapping subproblems | ⚠️ | **DP** | when no neat formula |
| huge exponent | ✅ **fast exp** | `Math.pow` | precision/overflow |
| primes up to n | ✅ **sieve** | per-number trial | amortized faster |
| exact big integers | ✅ **BigInt / mod** | plain Number | precision past 2^53 |
| parity / power-of-two | ✅ (bit) | modulo | bit ops are O(1) (folder 21) |

> Rule: **spot the formula/identity first; use fast exponentiation for powers, sieve for many primes, Euclid for gcd, and BigInt/mod for overflow. If no formula and subproblems overlap, fall back to DP.**

➡️ Next module: [23 · Interval Problems](../23-interval-problems/01-concepts-and-patterns.md)
