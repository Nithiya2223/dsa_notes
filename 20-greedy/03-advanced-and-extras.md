# Greedy — Advanced Topics & Extras

## 🚀 Advanced Patterns

### 1. Exchange argument (proving greedy is correct)
The standard proof: assume an optimal solution differs from the greedy one; show you can **swap** a
greedy choice in without making it worse, repeating until it matches greedy. If that always holds,
greedy is optimal. Practice articulating this for interval scheduling and Huffman coding.

### 2. Greedy + sorting by the right key
The art is the sort key: interval scheduling → end time; fractional knapsack → value/weight ratio;
"assign cookies" → both sorted ascending + two pointers; "queue reconstruction by height" → height
desc then insert by k.

### 3. Greedy with a heap
"Always take the best available": Task Scheduler, Reorganize String, Connect Ropes (Huffman-like),
IPO, Single-Threaded CPU. The heap supplies the next-best choice in O(log n).

### 4. Monotonic stack greedy (local exchange)
"Remove K Digits," "Create Maximum Number," "Remove Duplicate Letters" — keep a monotonic stack,
popping a worse earlier choice when a better one appears and budget allows (folder 24).

### 5. Coverage / sweep greedy
Jump Game II, Partition Labels, Min Number of Arrows, Video Stitching — extend a reachable boundary
greedily and "cut" when forced.

### 6. Huffman coding
Repeatedly merge the two least-frequent nodes (min-heap) → optimal prefix code. The canonical
provably-optimal greedy with a heap.

---

## 🧠 Edge Cases to Always Check

- **Empty / single element** → trivial answer.
- **All equal / already optimal** ordering.
- **Unreachable / infeasible** (Jump Game stuck, Gas Station total < 0) → return the failure value.
- **Ties** in the sort key — decide a consistent tiebreak.
- **Wrong key** is the silent killer — re-derive why the chosen key is safe.
- **Counterexample check** — before committing to greedy, try to break it on a tiny input.

---

## 🔗 Hybrid Problems

1. **Task Scheduler / Reorganize String** = Greedy + Heap (folder 16).
2. **Non-overlapping Intervals / Min Arrows** = Greedy + Intervals + Sorting (folders 13, 23).
3. **Remove K Digits / Remove Duplicate Letters** = Greedy + Monotonic Stack (folder 24).
4. **Assign Cookies** = Greedy + Two Pointers (folder 05).
5. **Jump Game II** = Greedy + BFS intuition (folder 18).
6. **Coin Change (canonical coins)** = Greedy; arbitrary coins → DP (folder 19).

---

## 🎯 Google / Meta / Amazon Specific Patterns

- **Google:** Hand of Straights, Gas Station, Candy, interval/coverage greedy — expects a correctness argument.
- **Meta:** Jump Game I/II, Partition Labels, Task Scheduler — fast greedy with clear reasoning.
- **Amazon:** Gas Station, Merge Triplets, Reorganize String, Two City Scheduling — practical greedy + sort/heap.

---

## ⏱️ Time Management in Interviews

- **Clarify (1 min):** is an optimum required, and is there an obvious local rule? constraints (large n hints greedy over DP).
- **Propose the greedy rule, then stress-test it out loud** with a small example before coding — this signals rigor.
- **State the sort key and why it's safe** (the exchange argument in one sentence).
- **If you find a counterexample, pivot to DP** immediately and say so.
- **Test:** infeasible case, ties, single element.

**Say out loud:** "I'll sort by end time and always keep the earliest-finishing compatible interval — by an exchange argument, that leaves the most room for the rest, so it's optimal."

---

## 📝 Template to Memorize

**Sort + sweep (interval/coverage greedy):**
```javascript
arr.sort((a, b) => a.key - b.key);     // pick the safe key (end time, ratio, ...)
let chosen = 0, boundary = -Infinity;
for (const item of arr) {
  if (safeToTake(item, boundary)) { chosen++; boundary = update(item); }
}
```

**Furthest-reach (jump/coverage):**
```javascript
let furthest = 0, end = 0, steps = 0;
for (let i = 0; i < n - 1; i++) {
  furthest = Math.max(furthest, i + reach(i));
  if (i === end) { steps++; end = furthest; }
}
```

---

## 🔄 Similar Topics — How to Distinguish

| Ask | Greedy? | Use instead | Why |
|-----|---------|-------------|-----|
| safe local choice → global optimum (provable) | ✅ | DP | greedy is faster & simpler |
| local choices **interact** / need to reconsider | ❌ | **DP** | greedy gives a wrong answer |
| "all solutions" | ❌ | **backtracking** | greedy gives one |
| max non-overlapping / coverage | ✅ | DP | sort + sweep is optimal |
| arbitrary coin change (min coins) | ❌ | **DP** | greedy fails on e.g. [1,3,4] |
| canonical coin change | ✅ | DP | greedy provably optimal |

> Rule: **provably-safe local choice → greedy (faster); interacting choices / "all solutions" / no safe ordering → DP or backtracking. Always counterexample-check before committing.**

➡️ Next module: [21 · Bit Manipulation](../21-bit-manipulation/01-concepts-and-patterns.md)
