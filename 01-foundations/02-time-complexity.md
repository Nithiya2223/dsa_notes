# Time Complexity

> The single most important skill an interviewer is testing: *can you reason about how your code scales?* Time complexity is the language for that.

---

## ⏱️ What Time Complexity Actually Measures

Time complexity does **NOT** measure seconds. Seconds depend on your CPU, the language, the
weather. Instead it measures **how the number of operations grows as the input grows**.

> Time complexity = "If I make the input twice as big, how much more work does my code do?"

We express it with **Big-O notation**, which describes the **upper bound on the growth rate** as
`n → ∞`. We deliberately ignore hardware and focus on the *shape* of the growth curve.

```
operations
   ^
   |                                   O(2^n)
   |                            O(n^2) /
   |                        ___/      /
   |                   ___/          /
   |              ___/    O(n log n)/
   |         ___/        ____------/  O(n)
   |    ___/      ___----
   |__/____----------------------------- O(log n)
   |________________________________________ O(1)
   +-------------------------------------------> input size n
```

---

## 🔢 How to Count Operations, Step by Step

Treat each "basic operation" (an assignment, comparison, arithmetic op, array access) as **1
unit**. Count how many run as a function of `n`.

```javascript
function sumArray(arr) {       // n = arr.length
  let total = 0;               // 1 operation
  for (let i = 0; i < arr.length; i++) { // loop runs n times
    total += arr[i];           // 1 operation per iteration -> n total
  }
  return total;                // 1 operation
}
// Total = 1 + n + 1 = n + 2 operations  ->  O(n)
```

We drop the `+2` (constants) and the result is **O(n)**. More on *why* dropping is valid below.

---

## 📊 Every Complexity Class You Need

| Class | Name | "If n doubles, work…" | Typical source |
|-------|------|------------------------|----------------|
| **O(1)** | Constant | stays the same | direct index, hashmap lookup, arithmetic |
| **O(log n)** | Logarithmic | grows by a constant amount | halving the search space (binary search) |
| **O(n)** | Linear | doubles | a single pass over the input |
| **O(n log n)** | Linearithmic | a bit more than doubles | efficient sorting, divide & conquer |
| **O(n²)** | Quadratic | quadruples | nested loops over the same input |
| **O(2ⁿ)** | Exponential | squares | trying all subsets / naive recursion |
| **O(n!)** | Factorial | explodes | generating all permutations |

### O(1) — Constant
Work is independent of input size.
```javascript
function first(arr) { return arr[0]; }       // one access, always
function isEven(n) { return n % 2 === 0; }   // one operation, always
```
**Graph:** a flat horizontal line.

### O(log n) — Logarithmic
Each step **eliminates a fraction** (usually half) of the remaining work. To go from `n` to `1`
by halving takes about `log₂(n)` steps. For n = 1,000,000 that's only ~20 steps.
```javascript
function binarySearch(arr, target) {     // arr is sorted
  let lo = 0, hi = arr.length - 1;
  while (lo <= hi) {
    const mid = (lo + hi) >> 1;          // middle index
    if (arr[mid] === target) return mid;
    if (arr[mid] < target) lo = mid + 1; // throw away left half
    else hi = mid - 1;                   // throw away right half
  }
  return -1;
}
```
**Graph:** rises fast at first, then nearly flat — extremely scalable.

### O(n) — Linear
Touch each element a constant number of times.
```javascript
function findMax(arr) {
  let max = arr[0];
  for (const x of arr) if (x > max) max = x; // one pass
  return max;
}
```
**Graph:** a straight diagonal line.

### O(n log n) — Linearithmic
Do `O(log n)` levels of work, each costing `O(n)`. This is the **best possible** for
comparison-based sorting.
```javascript
arr.sort((a, b) => a - b); // V8 uses TimSort -> O(n log n)
```
**Graph:** slightly steeper than linear; still very practical for large n.

### O(n²) — Quadratic
A loop inside a loop, both over `n`.
```javascript
function hasDuplicateBrute(arr) {
  for (let i = 0; i < arr.length; i++) {
    for (let j = i + 1; j < arr.length; j++) { // compares every pair
      if (arr[i] === arr[j]) return true;
    }
  }
  return false;
}
// pairs ≈ n*(n-1)/2  -> O(n^2)
```
**Graph:** a fast-rising parabola. Fine for n ≤ ~1,000, painful beyond.

### O(2ⁿ) — Exponential
Each element doubles the number of cases (e.g., include/exclude → all subsets).
```javascript
function fib(n) {                 // naive recursion
  if (n <= 1) return n;
  return fib(n - 1) + fib(n - 2); // two branches per call
}
// fib(50) makes ~2^50 calls -> effectively never finishes
```
**Graph:** a near-vertical wall. Usually a sign you need memoization/DP.

### O(n!) — Factorial
Generate all orderings.
```javascript
// permutations of n items -> n! of them. n=12 -> ~479 million.
```
**Graph:** worse than exponential. Only feasible for tiny n.

---

## 🔁 How to Analyze Loops, Nested Loops, and Recursion

### Sequential statements → **add**, then keep the biggest
```javascript
function f(arr) {
  for (const x of arr) console.log(x); // O(n)
  for (const x of arr) console.log(x); // O(n)
}
// O(n) + O(n) = O(2n) = O(n)
```

### Nested loops → **multiply**
```javascript
for (let i = 0; i < n; i++)       // n
  for (let j = 0; j < m; j++)     // m
    doWork();                     // -> O(n * m). If m == n, O(n^2).
```

### Loop whose range shrinks → often **O(n²)** or **O(log n)**
```javascript
for (let i = 0; i < n; i++)
  for (let j = i; j < n; j++)   // inner runs n, n-1, n-2, ... = n(n+1)/2 -> O(n^2)
    doWork();
```

### Loop that multiplies/divides the counter → **O(log n)**
```javascript
for (let i = 1; i < n; i *= 2) doWork(); // i = 1,2,4,8,... -> log2(n) iterations
```

### Recursion → count calls × work per call
Use the recurrence relation:
- `fib`: `T(n) = T(n-1) + T(n-2) + O(1)` → **O(2ⁿ)**.
- Binary search: `T(n) = T(n/2) + O(1)` → **O(log n)**.
- Merge sort: `T(n) = 2·T(n/2) + O(n)` → **O(n log n)**.

> Quick mental model (Master Theorem-lite): if you split into `a` subproblems of size `n/b`
> and do `O(n^d)` work to combine:
> - `a < b^d` → O(n^d) (combine dominates)
> - `a = b^d` → O(n^d · log n)
> - `a > b^d` → O(n^(log_b a)) (recursion dominates)

---

## ✂️ Dropping Constants and Lower-Order Terms — and Why It's Valid

Big-O describes growth **as n → ∞**. As n gets huge:
- A constant multiplier (the `3` in `3n`) doesn't change the *shape* of the curve.
- A lower-order term (`+ 5n` next to `n²`) becomes negligible compared to the dominant term.

```
True count: 3n² + 5n + 100
n = 10:     300 + 50 + 100   (lower terms are ~33% — still notable)
n = 1000:   3,000,000 + 5,000 + 100   (lower terms are ~0.17% — negligible)
n = 10^6:   3*10^12 + ...    (everything but n² is rounding error)
```

So we drop them: **3n² + 5n + 100 → O(n²)**.

**Why it's valid:** Big-O is about *asymptotic* behavior — how things scale at large input — and
about *comparing algorithms*. An O(n) algorithm will eventually beat an O(n²) one regardless of
constants. (Caveat: for small `n`, constants matter in *practice*, which is why insertion sort
beats merge sort on tiny arrays. Big-O is the scaling story, not the whole story.)

---

## ⚖️ Amortized Complexity (the dynamic array example)

**Amortized** complexity is the *average cost per operation over a sequence*, even if one
individual operation is occasionally expensive.

A JavaScript array grows dynamically. When it runs out of capacity, the engine allocates a
**bigger block** (typically 2×) and copies everything over — that single `push` is O(n)! But it
only happens occasionally.

```
capacity doubling:
push until full (cap 4) -> resize to 8 (copy 4)
push until full (cap 8) -> resize to 16 (copy 8)
...
Total copies for n pushes ≈ n + n/2 + n/4 + ... ≈ 2n  -> O(n) total
=> O(1) amortized per push
```

Because the expensive resizes are rare and the copy cost is spread across many cheap pushes, each
`push` is **O(1) amortized**. This is why we say array append is "O(1)" even though some
individual appends are O(n).

---

## 🎲 Best / Average / Worst Case

The same algorithm can have different complexities depending on the input:

| Case | Meaning | Example: linear search |
|------|---------|------------------------|
| **Best** | luckiest input | target is the first element → O(1) |
| **Average** | typical/random input | target somewhere in the middle → O(n) |
| **Worst** | unluckiest input | target absent or last → O(n) |

**In interviews, default to discussing the worst case** unless asked otherwise — it's the
guarantee. Quicksort is the classic gotcha: average O(n log n) but worst-case O(n²) on
already-sorted input with a bad pivot.

---

## ✅ Key Takeaways

1. Complexity counts **operations vs input size**, not seconds.
2. Memorize the ladder: **O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ) < O(n!)**.
3. **Nested loops multiply; sequential code adds; halving gives logs.**
4. Drop constants and lower-order terms — they don't change the asymptotic shape.
5. **Amortized** = average over a sequence (array push = O(1) amortized).
6. Discuss **worst case** by default in interviews.

➡️ Next: [03 · Space Complexity](./03-space-complexity.md)
