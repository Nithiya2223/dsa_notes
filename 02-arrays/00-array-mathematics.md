# Array Mathematics — The Formulas Behind the Patterns

> 📐 This file comes **before** the patterns for a reason. Almost every array technique's complexity
> and correctness falls out of a handful of mathematical facts. Once you can *derive* these on a
> whiteboard, you stop memorizing and start reasoning — which is exactly what interviewers reward.
>
> No code here. Pure math: definitions, step-by-step derivations, intuition, and the interview
> problem each fact unlocks.

---

## 1. What an Array Is — Mathematically

### Formal definition
An array is a **finite ordered sequence** of `n` elements:

```
A = [a₀, a₁, a₂, …, aₙ₋₁],   where n = length(A) ≥ 0
```

Formally, it's a **function** from an index set to values:

```
A : {0, 1, 2, …, n−1} → Values
A(i) = aᵢ
```

The domain `{0, …, n−1}` is the key idea: an array is a mapping from a **contiguous block of
integers** to stored values.

### Index mapping (the address formula)
Elements live in memory starting at some `base_address`, each occupying `element_size` bytes. The
address of element `i` is:

```
address(i) = base_address + (i × element_size)
```

**Derivation.** Element 0 sits at `base_address`. Element 1 sits one slot later, at
`base_address + element_size`. Element 2 at `base_address + 2·element_size`. By induction, element
`i` is `i` slots past the base:

```
address(0) = base_address + 0·element_size
address(1) = base_address + 1·element_size
…
address(i) = base_address + i·element_size   ∎
```

### Why 0-based indexing is mathematically natural
With 0-based indexing the offset *is* the index: element `i` is exactly `i` slots from the start, so
the formula is the clean `base + i·size`. With 1-based indexing you'd carry a correction everywhere:

```
0-based:  address(i) = base + i·size           ← offset = index
1-based:  address(i) = base + (i−1)·size        ← offset = index − 1  (extra subtraction forever)
```

0-based indexing makes the index **equal** to the distance from the start. The first element is
"0 away," not "1 away." This is why pointer arithmetic, modular arithmetic (`i % n`), and half-open
ranges `[i, j)` all behave cleanly with 0-based indices.

### Why random access is O(1) — derived
Computing `address(i)` is **one multiplication and one addition**, regardless of `i` or `n`:

```
address(i) = base_address + (i × element_size)
             └──────────── constant number of arithmetic ops ───────────┘
```

There is no loop, no scanning — the work does not grow with `n`. Constant work ⇒ **O(1)** access.
This is the single most important consequence of the address formula.

### What "contiguous" means — and why it enables the formula
**Contiguous** means the elements occupy **consecutive memory addresses with no gaps**:

```
 index:     0        1        2        3
         +--------+--------+--------+--------+
 addr:    base    base+s   base+2s  base+3s        (s = element_size)
         +--------+--------+--------+--------+
```

Contiguity is *exactly* the assumption that makes `address(i) = base + i·size` valid: each step of
one index moves you a fixed `element_size` forward. If elements were scattered (like linked-list
nodes), there would be no arithmetic relationship between index and address, and you'd have to follow
pointers — turning O(1) access into O(n). **Contiguity ⇔ constant-stride ⇔ O(1) address arithmetic.**

---

## 2. Counting Subarrays

### Definition
A **subarray** `A[i..j]` is a **contiguous** slice with `0 ≤ i ≤ j ≤ n−1`. It's defined by its two
endpoints, with the constraint that start ≤ end.

### Derivation — total number of subarrays
Count by starting index `i`, asking "how many valid end indices `j` exist?"

```
i = 0  → j ∈ {0, 1, 2, …, n−1}   → n     choices
i = 1  → j ∈ {1, 2, …, n−1}      → n−1   choices
i = 2  → j ∈ {2, …, n−1}         → n−2   choices
…
i = k  → j ∈ {k, …, n−1}         → n−k   choices
…
i = n−1→ j ∈ {n−1}               → 1     choice
```

Summing over all start indices:

```
Total = n + (n−1) + (n−2) + … + 2 + 1 = Σ_{k=1}^{n} k = n(n+1)/2
```

### Proving the sum 1 + 2 + … + n = n(n+1)/2 (Gauss pairing)
Write the sum forwards and backwards and add term by term:

```
S        =   1   +   2   +   3   + … + (n−1) +  n
S        =   n   + (n−1) + (n−2) + … +   2   +  1
─────────────────────────────────────────────────  (add columns)
2S       = (n+1) + (n+1) + (n+1) + … + (n+1) + (n+1)
```

Each of the `n` columns sums to `(n+1)`, so:

```
2S = n(n+1)   ⇒   S = n(n+1)/2   ∎
```

**Intuition.** Pair the smallest with the largest (1 + n), the next pair (2 + (n−1)), … — every pair
sums to `n+1`, and there are `n/2` pairs. Visually, two staircases of height `n` interlock into a
perfect `n × (n+1)` rectangle, and the answer is half of it.

```
■                ■ □ □ □ □        Two triangular "staircases" of dots
■ ■        +     ■ ■ □ □ □    =    fit into an n × (n+1) rectangle.
■ ■ ■            ■ ■ ■ □ □         Each triangle = half = n(n+1)/2.
```

### Result table
| Array length n | Total subarrays | Formula |
|----------------|-----------------|---------|
| 1 | 1 | 1(2)/2 |
| 2 | 3 | 2(3)/2 |
| 3 | 6 | 3(4)/2 |
| 4 | 10 | 4(5)/2 |
| 5 | 15 | 5(6)/2 |
| n | n(n+1)/2 | n(n+1)/2 |

### Interview connection
**"Why is the brute force for subarray problems O(n²)?"** Because there are exactly `n(n+1)/2 =
Θ(n²)` subarrays. If your algorithm examines each subarray once (even in O(1) per subarray), you're
already doing Θ(n²) work. This is the lower bound you're trying to beat with prefix sums or sliding
windows — and it's why "examine every subarray" is the textbook O(n²) baseline for problems like
*Maximum Subarray* and *Subarray Sum Equals K*.

---

## 3. Counting Subsequences

### Definition
A **subsequence** does **not** need to be contiguous: it keeps the **relative order** of the chosen
elements but may skip any of them. E.g. for `[a, b, c]`, `[a, c]` is a subsequence (skip `b`), but
`[c, a]` is not (order changed).

### Derivation — total number of subsequences
For each of the `n` elements, make an **independent binary choice**: *include it* or *exclude it*.

```
element 0:  2 choices (in / out)
element 1:  2 choices
…
element n−1: 2 choices
```

By the multiplication principle (independent choices multiply):

```
Total subsequences = 2 × 2 × … × 2  (n factors) = 2ⁿ
```

This **counts the empty subsequence** (all "exclude"). To exclude the empty one:

```
Non-empty subsequences = 2ⁿ − 1
```

### Why polynomial vs exponential matters
Subarrays are pinned by **two endpoints** → `Θ(n²)` of them (polynomial). Subsequences are defined by
an **independent yes/no per element** → `2ⁿ` of them (exponential). One choice per *pair of
positions* vs one choice per *element* is the whole difference.

| n | Subarrays = n(n+1)/2 | Subsequences = 2ⁿ |
|---|----------------------|-------------------|
| 1 | 1 | 2 |
| 3 | 6 | 8 |
| 5 | 15 | 32 |
| 10 | 55 | 1024 |
| 20 | 210 | 1,048,576 |

Notice how the right column explodes. At `n = 20`, there are ~5,000× more subsequences than
subarrays.

### Interview connection
**"Why do subsequence problems often need O(2ⁿ) backtracking or O(n²)/O(n·m) DP?"** Because the
*search space itself* is `2ⁿ`. Enumerating every subsequence (e.g. naive *Subsets*, brute-force
*Longest Increasing Subsequence*) is inherently exponential. DP rescues these by reusing overlapping
subproblems — collapsing the `2ⁿ` space into a polynomial table (e.g. LIS in O(n²) or O(n log n), LCS
in O(n·m)). The exponential count is precisely *why* DP exists for subsequence problems.

---

## 4. Counting Subsets (vs Subsequences vs Subarrays)

These three are constantly confused. Here's the precise distinction:

| Term | Contiguous? | Order matters? | Count |
|------|-------------|----------------|-------|
| **Subarray** | **Yes** | Yes (it's a slice) | n(n+1)/2 |
| **Subsequence** | No | Yes (relative order kept) | 2ⁿ |
| **Subset** | No | No (just membership) | 2ⁿ |

### Why subsequences and subsets have the *same* count but are *different* things
Both reduce to one binary choice per element (in / out), so both number `2ⁿ`. The difference is what
a chosen collection **means**:

- A **subset** is an unordered membership set: `{a, c}` and `{c, a}` are the **same** subset.
- A **subsequence** is an ordered selection that inherits the array's order: the subsequence drawn
  from positions {0, 2} of `[a, b, c]` is the ordered list `[a, c]`.

The *counting* is identical because choosing **which positions to include** is the same yes/no
decision in both cases. The *interpretation* differs: a subset forgets order entirely, while a
subsequence preserves the original left-to-right order. (For a set of distinct elements there's a
one-to-one correspondence between subsets and the positions you'd include, which is why the counts
coincide.) When a problem says "any order is fine / just pick elements" think **subset**; when it
says "keep the order they appear in" think **subsequence**.

---

## 5. Prefix Sum Mathematics

### Definition
Define the **prefix sum array** `P` of length `n+1`:

```
P[0] = 0
P[i] = a₀ + a₁ + … + a_{i−1}   for 1 ≤ i ≤ n
```

So `P[i]` is "the sum of the first `i` elements." The leading `P[0] = 0` (empty prefix) is what makes
the range formula uniform with no special case at index 0.

### The range-sum formula — derivation
Claim:

```
sum(A[i..j]) = P[j+1] − P[i]      (inclusive range i..j)
```

**Algebraic proof.** Expand both prefix sums:

```
P[j+1] = a₀ + a₁ + … + a_{i−1} + aᵢ + a_{i+1} + … + a_j
P[i]   = a₀ + a₁ + … + a_{i−1}
─────────────────────────────────────────────────────── subtract
P[j+1] − P[i] =                    aᵢ + a_{i+1} + … + a_j   ∎
```

The shared front portion `a₀ … a_{i−1}` cancels exactly, leaving precisely the range `A[i..j]`.

### Why this turns O(n) queries into O(1)
- **Preprocessing:** building `P` is one pass — `n` additions → **O(n)** once.
- **Each query:** `P[j+1] − P[i]` is **one subtraction** → **O(1)**, regardless of how wide the range
  is.

So `q` range-sum queries cost `O(n + q)` instead of the naive `O(n·q)`. The cost of summing the range
is "paid in advance" and shared across all queries.

### Worked numeric example
Let `A = [3, 1, 4, 1, 5]` (n = 5). Build `P` (length 6):

```
P[0] = 0
P[1] = 0 + 3              = 3
P[2] = 3 + 1              = 4
P[3] = 4 + 4              = 8
P[4] = 8 + 1              = 9
P[5] = 9 + 5              = 14

A:        3   1   4   1   5
index:    0   1   2   3   4
P:     0   3   4   8   9   14
index: 0   1   2   3   4   5
```

Three O(1) range queries:

```
sum(A[1..3]) = P[4] − P[1] = 9 − 3  = 6     (check: 1+4+1 = 6 ✓)
sum(A[0..4]) = P[5] − P[0] = 14 − 0 = 14    (check: 3+1+4+1+5 = 14 ✓)
sum(A[2..2]) = P[3] − P[2] = 8 − 4  = 4     (check: just a₂ = 4 ✓)
```

### Interview connection
**"Subarray Sum Equals K — why does prefix sum + hashmap give O(n)?"** Because `sum(A[i..j]) = k`
means `P[j+1] − P[i] = k`, i.e. `P[i] = P[j+1] − k`. So the problem "find a subarray summing to `k`"
becomes "find **two prefix sums that differ by `k`**." As you sweep `j` left to right, you ask "have I
already seen the prefix value `P[j+1] − k`?" — an **O(1) hashmap lookup**. One pass, O(n) total. The
algebra of `P[j+1] − P[i] = k` is the entire reason the hashmap trick works.

---

## 6. The Sliding Window — Mathematical Intuition

### Number of fixed-size windows
A window of size `k` is identified by its **start index**. The start can range so that the window
`[start, start + k − 1]` stays inside `[0, n−1]`:

```
start + k − 1 ≤ n − 1   ⇒   start ≤ n − k
```

So `start ∈ {0, 1, 2, …, n−k}`. Counting those values:

```
number of windows = (n − k) − 0 + 1 = n − k + 1
```

| Array length n | Window size k | Number of windows = n−k+1 |
|----------------|---------------|---------------------------|
| 5 | 2 | 4 |
| 5 | 3 | 3 |
| 5 | 5 | 1 |
| n | k | n − k + 1 |

(Sanity check: `k = n` gives exactly 1 window; `k = 1` gives `n` windows.)

### Why sliding window is O(n) — the amortization argument
The window's right edge moves from `0` to `n−1` (each element **enters** once), and the left edge also
moves from `0` to at most `n−1` (each element **leaves** at most once). Total edge movements:

```
(right moves) + (left moves) ≤ n + n = 2n  ⇒  O(n)
```

Even though there's a nested "shrink" loop, **each element is added once and removed once** across the
entire run, so the *total* work is `2n`, not `n` per step. That's the amortized insight: count total
operations across the whole algorithm, not per outer iteration.

### Contrast with brute force
Recomputing each window from scratch costs `O(k)` per window, and there are `n−k+1` windows:

```
brute force = O(k) × O(n − k + 1) = O(k(n − k + 1)) = O(nk)  in the worst case (e.g. k ≈ n/2)
```

Sliding window replaces the `O(k)` recomputation with an **O(1) update** (add the entering element,
subtract the leaving one), collapsing `O(nk)` to `O(n)`. The math: you stop redoing the overlap
between consecutive windows.

---

## 7. Two-Pointer Convergence — Mathematical Proof

### Setup
Opposite-ends two pointers: `left = 0`, `right = n−1`, converging until `left ≥ right`. At each step
you do `left++`, or `right--`, or both.

### Proof that total movements ≤ n ⇒ O(n)
Define the **gap** `g = right − left`. Initially `g = (n−1) − 0 = n−1`.

- `left++` decreases `g` by 1.
- `right--` decreases `g` by 1.
- doing both decreases `g` by 2.

Every iteration strictly decreases `g` by at least 1. The loop runs while `left < right`, i.e. while
`g ≥ 1`. Starting from `g = n−1` and dropping by ≥ 1 each step, the number of iterations is at most:

```
iterations ≤ n − 1  ⇒  O(n)
```

Equivalently: each pointer only ever moves *inward* and never resets, so the combined travel of both
pointers is bounded by `n`. **One pass, O(n), O(1) extra space.**

### Why we can safely discard an element in sorted Two Sum (proof by contradiction)
Setup: sorted array, looking for a pair summing to `target`. Pointers `left`, `right`. Suppose
`A[left] + A[right] > target`, and we're about to do `right--` (discard `A[right]`).

**Claim:** discarding `A[right]` cannot lose any valid pair.

**Proof by contradiction.** Suppose discarding `A[right]` *does* lose a valid pair — i.e. there exists
some index `m` with `left ≤ m < right` such that `A[m] + A[right] = target`. Because the array is
sorted, `A[m] ≤ A[left]`. Then:

```
A[m] + A[right] ≤ A[left] + A[right] > target
⇒ A[m] + A[right] could only be ≤ A[left] + A[right], but we assumed it equals target,
   while A[left] + A[right] is already strictly greater than target.
```

So `A[m] + A[right] ≤ A[left] + A[right]`, yet we need it to equal `target < A[left] + A[right]`. Even
the **largest** available left value (`A[left]`) overshoots the target when paired with `A[right]`;
any smaller `A[m]` paired with `A[right]` is `≤` that and so can only be... still we need it to *equal*
target. The only way `A[m] + A[right] = target` is if `A[m] < A[left]` brings the sum down to target —
but `A[m]` with `m ≥ left` satisfies `A[m] ≥ A[left]` (sorted!), a contradiction. Hence **no valid
pair uses `A[right]`**, and discarding it is safe. The symmetric argument (sum < target ⇒ `left++`)
holds because `A[right]` is the largest partner available for `A[left]`. ∎

**Intuition.** When the sum is too big, the current `right` is "too heavy" for *every* remaining left
(they're all ≤ the current left, which already overshot), so `right` can never be part of a solution
and is safely dropped.

---

## 8. Kadane's Algorithm — Mathematical Basis

### Problem
*Maximum Subarray*: find the contiguous subarray with the largest sum.

### State definition
```
maxEndingHere(i) = the maximum sum of a subarray that ENDS EXACTLY at index i
```

The crucial word is "ends exactly at `i`" — every such subarray includes `A[i]` as its last element.

### The recurrence
```
maxEndingHere(i) = max( A[i],  maxEndingHere(i−1) + A[i] )
maxEndingHere(0) = A[0]
```

### Proof of correctness — why exactly two cases (no third)
A subarray ending at `i` is some `A[s..i]` with `s ≤ i`. Split on whether `s = i`:

1. **Case `s = i`:** the subarray is just `[A[i]]`. Its sum is `A[i]`.
2. **Case `s < i`:** the subarray is `A[s..i] = A[s..i−1]` **followed by** `A[i]`. Its sum is
   `sum(A[s..i−1]) + A[i]`. Among all such `s < i`, the best choice maximizes `sum(A[s..i−1])`, which
   is **by definition** `maxEndingHere(i−1)`. So the best Case-2 value is `maxEndingHere(i−1) + A[i]`.

**There is no third case:** every subarray ending at `i` either starts *at* `i` (Case 1) or starts
*before* `i` (Case 2) — these are mutually exclusive and exhaustive over `s ≤ i`. Taking the max of
the two best options gives the overall best subarray ending at `i`:

```
maxEndingHere(i) = max( A[i],  maxEndingHere(i−1) + A[i] )   ∎
```

### The answer
The global maximum subarray ends at *some* index, so:

```
maxSubarray = max over all i of  maxEndingHere(i)
```

We track this running maximum (`maxSoFar`) as we go — one pass, O(n) time, O(1) space.

### Worked example
`A = [−2, 1, −3, 4, −1, 2, 1, −5, 4]`

| i | A[i] | maxEndingHere(i) = max(A[i], prev + A[i]) | maxSoFar |
|---|------|------------------------------------------|----------|
| 0 | −2 | −2 | −2 |
| 1 | 1 | max(1, −2+1=−1) = 1 | 1 |
| 2 | −3 | max(−3, 1+(−3)=−2) = −2 | 1 |
| 3 | 4 | max(4, −2+4=2) = 4 | 4 |
| 4 | −1 | max(−1, 4+(−1)=3) = 3 | 4 |
| 5 | 2 | max(2, 3+2=5) = 5 | 5 |
| 6 | 1 | max(1, 5+1=6) = 6 | **6** |
| 7 | −5 | max(−5, 6+(−5)=1) = 1 | 6 |
| 8 | 4 | max(4, 1+4=5) = 5 | 6 |

Answer **6**, the subarray `A[3..6] = [4, −1, 2, 1]`. Notice at `i = 2` the running sum went negative
(`−2`), so at `i = 3` the recurrence "restarted" by choosing `A[3] = 4` over `−2 + 4 = 2` — discarding
the harmful prefix. That restart *is* Case 1 winning over Case 2.

---

## 9. Mathematical Properties of Sorted Arrays

Assume `A[0] ≤ A[1] ≤ … ≤ A[n−1]`. Sortedness creates structure that algorithms exploit:

### Monotone predicate (why binary search works)
Define a yes/no predicate `pred(i)` that is **monotone** — once true, always true (or vice versa). For
example, for target `t`, `pred(i) = (A[i] ≥ t)`. In a sorted array this predicate looks like:

```
A:      2   4   4   7   9   11        target t = 7
pred:   F   F   F   T   T   T         (A[i] ≥ 7?)
                    ↑ the boundary is unique
```

All `F`s are on the left, all `T`s on the right, with a **single transition point**. Binary search
finds that boundary. Sortedness is *exactly* the condition that makes such a predicate monotone —
without it, T/F would be scattered and you couldn't discard half the array.

### Other O(1) consequences of sortedness
| Quantity | Location | Why |
|----------|----------|-----|
| Number of inversions | 0 | No pair `i<j` has `A[i] > A[j]` (sorted) — see §10 |
| Minimum | `A[0]` | Everything is ≥ it |
| Maximum | `A[n−1]` | Everything is ≤ it |
| Median | `A[⌊n/2⌋]` | Sorted order *is* rank order |
| k-th smallest | `A[k−1]` | The element at rank `k` (1-indexed) is at index `k−1` |

Each of these is **O(1)** *only because* the array is sorted — the position in the array equals the
rank. In an unsorted array, finding the k-th smallest costs O(n) (quickselect) or O(n log n) (sort).

### Binary search complexity — the invariant and the log
**Invariant:** at every step, `answer ∈ [left, right]`. We never discard the half containing the
answer (guaranteed by the monotone predicate).

**Halving:** each step compares the middle and discards one half, so the interval size goes:

```
n  →  ⌊n/2⌋  →  ⌊n/4⌋  →  …  →  1
```

**Counting steps:** how many halvings reduce `n` to `1`?

```
n / 2^s = 1   ⇒   2^s = n   ⇒   s = log₂(n)
```

So after `⌈log₂ n⌉` steps the interval has size 1 and we're done ⇒ **O(log n)**. Intuition: each
comparison yields one *bit* of information about where the answer is, and locating one item among `n`
requires `log₂ n` bits.

---

## 10. Inversion Count & Sorting Mathematics

### Definition
An **inversion** is a pair of indices `(i, j)` with `i < j` but `A[i] > A[j]` — a pair that's "out of
order." A sorted array has **0** inversions; a reverse-sorted array has the **maximum**.

### Maximum number of inversions
The most inversions occur when *every* pair is out of order (reverse-sorted). The number of pairs
`(i, j)` with `i < j` is the number of ways to choose 2 indices from `n`:

```
max inversions = C(n, 2) = n(n−1)/2
```

### Deriving C(n, 2) = n(n−1)/2
By the combinations formula:

```
C(n, 2) = n! / (2! · (n−2)!) = [n · (n−1) · (n−2)!] / [2 · (n−2)!] = n(n−1)/2
```

**Combinatorial intuition.** There are `n` choices for the first index and `n−1` for the second →
`n(n−1)` *ordered* pairs. But `(i, j)` and `(j, i)` are the same unordered pair, so divide by 2 →
`n(n−1)/2`.

| n | Max inversions = n(n−1)/2 |
|---|---------------------------|
| 2 | 1 |
| 3 | 3 |
| 4 | 6 |
| 5 | 10 |

### Interview connection
**Bubble sort performs exactly (number of inversions) adjacent swaps**, because each swap of adjacent
out-of-order elements fixes exactly one inversion, and the array is sorted precisely when zero
inversions remain. A fully reversed array has `n(n−1)/2 = Θ(n²)` inversions, so bubble sort does
`Θ(n²)` swaps in the worst case — that's *why* it's an O(n²) algorithm. More broadly, the inversion
count is the "distance from sorted," and merge sort can **count inversions in O(n log n)** during its
merge step (a classic hard problem) — far below the `Θ(n²)` you'd pay by checking all pairs.

---

## 11. Amortized Analysis — Dynamic Array Growth

Interview languages (JavaScript, Python, Java's `ArrayList`) use **dynamic arrays** that grow
automatically. Appending is "usually O(1)" but *occasionally* triggers an O(n) resize. The math shows
the **average** is O(1).

### The doubling strategy
Start with capacity 1; whenever the array is full, **double** the capacity and copy everything over.
Inserting `n` elements triggers resizes (copies) at sizes:

```
1, 2, 4, 8, …, up to n   (powers of two)
```

### Total copy cost — geometric series
The copies during all resizes total:

```
1 + 2 + 4 + 8 + … + n  (where n is the largest power of two ≤ final size)
```

### Deriving the geometric series sum
Let `S = 1 + 2 + 4 + … + 2ᵏ`. Multiply both sides by 2:

```
S      =  1 + 2 + 4 + … + 2ᵏ
2S     =      2 + 4 + … + 2ᵏ + 2^{k+1}
───────────────────────────────────────  subtract the first from the second
2S − S =  2^{k+1} − 1
⇒  S   =  2^{k+1} − 1
```

So `1 + 2 + 4 + … + 2ᵏ = 2^{k+1} − 1`. Setting `2ᵏ ≈ n`, the total copying is `≈ 2n − 1`.

### Amortized cost per insertion
```
total work for n inserts ≈ (2n − 1) copies + n placements ≈ 3n − 1 = O(n)
amortized cost per insert = O(n) / n = O(1)
```

Even though a *single* `push` that triggers a resize costs O(n), those expensive resizes are rare and
their cost is "smeared" across the many cheap pushes that follow. Concretely: the total cost of `n`
appends is `Θ(n)`, so each append is **O(1) amortized**. The doubling (geometric growth) is essential
— growing by a *constant* amount each time would give `1 + 2 + 3 + … + n = Θ(n²)` total, i.e. O(n) per
insert.

---

## 12. Coordinate Compression — Mathematical Basis

### The problem
Array **values** can be huge (up to 10⁹) while the array **length** `n` is small (≤ 10⁵). Many
techniques (frequency arrays, BITs) want to index by value, but you can't allocate a 10⁹-size array.
**Coordinate compression** replaces each value by its **rank**, shrinking the value range to
`[0, n−1]` while preserving relative order.

### Formal definition
Map each value to the count of *strictly smaller* values present:

```
compressed[i] = | { j : A[j] < A[i] } |
```

With distinct values this assigns the smallest value rank 0, the next rank 1, …, the largest rank
`n−1`. (With duplicates, equal values get equal ranks; use ≤ or a stable scheme depending on need.)
Because it only uses comparisons, **relative order is preserved**: `A[i] < A[k] ⇔ compressed[i] <
compressed[k]`.

### Example
```
A          = [100, 400, 200, 300]
sorted vals =  100, 200, 300, 400
ranks:        100→0, 200→1, 300→2, 400→3
compressed = [  0,   3,   1,   2 ]
```

The values went from the range `[100, 400]` to the dense range `[0, 3]`, and the order is identical
(`100 < 200 < 300 < 400` ↔ `0 < 1 < 2 < 3`).

### Why it works and what it costs
- **Correctness:** anything that depends only on the **order** of values (ranking, inversions,
  "smaller/greater than", BIT/segment-tree indexing) is unchanged, because compression is an
  order-preserving (monotone) bijection on the present values.
- **Cost:** sort the distinct values and assign ranks (often via binary search) → **O(n log n)** to
  build, then **O(1)** or **O(log n)** lookups.

### Interview connection
When values reach 10⁹ but `n ≤ 10⁵`, you **can't** make a frequency/BIT array indexed by value — but
after compression the indices live in `[0, n−1]`, so a plain array works. This is the standard setup
for **Count of Smaller Numbers After Self**, **Count of Range Sum**, and offline range-query problems:
compress coordinates, then use a Fenwick/segment tree indexed by rank instead of a hashmap, gaining
cache efficiency and simpler O(log n) updates.

---

## 13. Mathematical Patterns in Common Interview Formulas

A quick-reference table of the formulas that recur across array problems — recognizing them lets you
state complexity and feasibility instantly.

| Formula | What it counts | Where it appears |
|---------|----------------|------------------|
| `n(n+1)/2` | Total subarrays (slices) | Brute-force subarray problems → O(n²) baseline (§2) |
| `2ⁿ` | Total subsets / subsequences | Backtracking, subset enumeration, DP (§3, §4) |
| `n(n−1)/2` | Unordered pairs `(i, j)`, `i < j` | Two-sum variants, inversion count, all-pairs (§10) |
| `n − k + 1` | Windows of size `k` | Sliding window (§6) |
| `⌊n/2⌋` | Median / middle index | Binary search midpoint, quickselect (§9, §14) |
| `log₂(n)` | Halving steps | Binary search, divide-and-conquer (§9) |
| `C(n, r) = n!/(r!(n−r)!)` | Combinations (choose `r` of `n`) | Combinatorics, path counting |
| `2^{k+1} − 1` | Geometric series `1+2+…+2ᵏ` | Dynamic-array amortized analysis (§11) |
| `j − i + 1` | Length of inclusive range `A[i..j]` | Subarray length, window size (§14) |

> Pattern: **`Θ(n²)` formulas** (`n(n±1)/2`) signal "examine all subarrays/pairs"; **`2ⁿ`** signals
> "examine all subsets/subsequences"; **`log₂ n`** signals "halving." Spotting which one governs your
> brute force tells you immediately what complexity you must beat.

---

## 14. Off-by-One — The Mathematics of Boundaries

Off-by-one errors are the #1 source of array bugs. Derive each boundary from first principles and you
never have to guess. Assume a **0-indexed** array of length `n`.

### Valid index range
Elements occupy indices `0, 1, …, n−1`. Counting them:

```
(n − 1) − 0 + 1 = n elements      ← the "+1" counts both endpoints inclusively
```

So the **last index is `n − 1`** (there are `n` elements, the first at 0, hence the last at `n−1`).
Accessing `A[n]` is out of bounds — a classic off-by-one.

### Length of an inclusive range A[i..j]
Count integers from `i` to `j` **inclusive**:

```
length = j − i + 1
```

**Derivation.** The indices are `i, i+1, …, j`. Subtracting `i` from each shifts them to
`0, 1, …, j−i`, which is `(j − i) + 1` values. The "+1" is the inclusive-both-ends correction (same
reason `[3..7]` contains 5 numbers, not 4). Forgetting the `+1` is the canonical off-by-one.

### Midpoint — and why `low + (high − low)/2` beats `(low + high)/2`
The midpoint of `[low, high]` is:

```
mid = ⌊(low + high) / 2⌋
```

Mathematically `(low + high)/2` and `low + (high − low)/2` are **equal**. But the second form avoids
**integer overflow**: if `low` and `high` are both near the maximum integer, `low + high` can exceed
the maximum and wrap around to a negative/garbage value, whereas `high − low` is a small
non-negative gap, so `low + (high − low)/2` stays in range:

```
(low + high)/2          →  low + high might OVERFLOW before the divide
low + (high − low)/2     →  high − low is small; no overflow; same value
```

(JavaScript numbers are 64-bit floats so this rarely overflows in JS, but it *does* in fixed-width
integer languages — and interviewers expect the safe form.)

### Sliding window: last valid start index
A size-`k` window starting at `start` occupies `[start, start + k − 1]`, which must fit inside
`[0, n−1]`:

```
start + k − 1 ≤ n − 1   ⇒   start ≤ n − k
```

So the **last valid start is `n − k`**, and there are `n − k + 1` windows (matches §6). Using `n − k +
1` as a start, or looping `start ≤ n − k + 1`, runs off the end — another off-by-one.

### Two pointers: initialization and termination
- **Initialize:** `left = 0`, `right = n − 1` (the two extreme valid indices).
- **Terminate with `left < right`, not `left ≤ right`.**

**Why `<` and not `≤`?** When `left == right`, both pointers refer to the **same single element**. For
pair-based problems (two-sum, container, palindrome check) a "pair" needs **two distinct indices**;
comparing an element with itself is meaningless and can produce false matches (e.g. claiming `A[m] +
A[m] = target` using one element twice). Stopping at `left < right` guarantees the two pointers always
index **different** elements. (For problems that legitimately process a lone middle element, you'd use
`≤` deliberately — but the default pairing pattern uses `<`.)

> **Boundary mantra.** Every "+1" or "−1" in array code comes from one of two facts:
> *inclusive ranges count both endpoints* (`j − i + 1`), and *0-indexing puts the last of `n`
> elements at `n − 1`*. Derive from these two and the off-by-ones disappear.

---

## ✅ Why This File Comes First

Every pattern in `01-concepts-and-patterns.md` is an *application* of the math above:

- **O(n²) brute force** ⇐ there are `n(n+1)/2` subarrays (§2).
- **Prefix sums give O(1) range queries** ⇐ `P[j+1] − P[i]` cancellation (§5).
- **Sliding window is O(n)** ⇐ each element enters/leaves once (§6).
- **Two pointers is O(n) and correct** ⇐ gap shrinks each step + the discard proof (§7).
- **Kadane's is correct** ⇐ the two-case recurrence proof (§8).
- **Binary search is O(log n)** ⇐ halving `log₂ n` times over a monotone predicate (§9).
- **`push` is O(1) amortized** ⇐ the geometric-series resize cost (§11).

Read these derivations once, and you'll *reconstruct* the patterns under interview pressure instead of
recalling them from memory.

➡️ Now read: [01 · Concepts & Patterns](./01-concepts-and-patterns.md)
