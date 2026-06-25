# How To Think About Problems ⭐

> This is the most important file in the course. Patterns are useless if you can't systematically *get* to them under pressure. This is the repeatable framework that turns panic into process.

The framework, in one line:
**READ → CONSTRAIN → EXAMPLE → BRUTE FORCE → OPTIMIZE → CODE → TEST.**
Never skip a step in an interview. Below is each step in depth.

---

## 1️⃣ READ — A Framework for Reading a Problem

Don't start coding. Don't even start thinking about solutions. First, **extract the four facts**:

| Extract | Question to answer |
|---------|--------------------|
| **Input** | What type? Array? String? Tree? Graph? Sorted? Contains negatives/duplicates? Range of values? |
| **Output** | What exactly do I return? A boolean? An index? The actual elements? *All* answers or just one? Count vs the thing itself? |
| **Constraints** | What are the bounds on n and on the values? (This reveals the target complexity — see step 2.) |
| **Rules/edge conditions** | Can the input be empty? Negative? Are there ties? Is the input modifiable in place? |

**Say it back to the interviewer** in your own words. *"So I'm given an unsorted array of integers,
possibly with duplicates and negatives, and I need to return the indices of the two numbers that
add to a target — and I can assume exactly one solution exists. Is that right?"* This both confirms
understanding and buys thinking time.

> 🚩 If you start coding before you can state input/output/constraints out loud, you're guessing.

---

## 2️⃣ CONSTRAIN — How Constraints Reveal the Expected Complexity

The constraints are a **cheat sheet the problem hands you**. The size of `n` tells you what
complexity you're allowed.

| Constraint | Target complexity | What it rules in/out |
|------------|-------------------|----------------------|
| n ≤ 10–12 | O(n!) or O(2ⁿ) | brute-force permutations/subsets are fine |
| n ≤ 20–25 | O(2ⁿ) | bitmask DP, subset enumeration |
| n ≤ 100–500 | O(n³) | three nested loops, interval DP |
| n ≤ 1,000–5,000 | O(n²) | nested loops, basic DP — and **O(n²) is probably the intended answer** |
| n ≤ 10⁵ | O(n log n) | you must sort / heap / binary search; O(n²)=10¹⁰ is too slow |
| n ≤ 10⁶ | O(n) or O(n log n) | single pass, two pointers, sliding window |
| n ≤ 10⁹ or 10¹⁸ | O(log n) or O(1) | binary search on the answer, math/closed-form |

**Worked example:** "Array of up to 10⁵ integers, find if any two sum to target." 10⁵ means O(n²)
(10¹⁰ ops) is too slow → the intended solution is O(n) (hashmap) or O(n log n) (sort + two
pointers). The constraint *told* you to abandon the double loop.

> 💡 Reverse-engineer the algorithm from the bound: **"What technique has exactly this complexity?"**
> See the [Big-O cheatsheet](./04-big-o-cheatsheet.md) table for the mapping.

---

## 3️⃣ EXAMPLE — Generate Examples and Edge Cases Before Coding

Build at least **three** concrete examples *by hand* before writing code:

1. **A normal case** — typical input, work the answer out manually so you have a target.
2. **A tricky case** — duplicates, negatives, ties, unsorted, the maximum size.
3. **Edge cases** — the ones interviewers love:
   - Empty input (`[]`, `""`).
   - Single element.
   - All elements equal.
   - Already sorted / reverse sorted.
   - Negative numbers / zero.
   - Integer overflow (less of an issue in JS, but watch large products).
   - Cycles (linked lists/graphs), self-loops, disconnected components.

Working an example by hand often **reveals the pattern**: you notice "oh, I keep looking back to
see if I've seen this number" → hashmap; or "I keep comparing the two ends" → two pointers.

```
Example for Two Sum:
  nums = [2, 7, 11, 15], target = 9
  By hand: I see 2, I need 7. I see 7 -> found! indices [0,1].
  Insight: "for each number, I need target - number" -> store seen numbers in a map.
```

---

## 4️⃣ BRUTE FORCE — Always State It First

**Always** articulate the brute-force solution, even if you won't code it. Why:
- It proves you understand the problem.
- It gives you a **correct baseline** to optimize from and to test against.
- Interviewers often *want* to hear it before the optimal — jumping straight to a memorized optimal looks like pattern-matching, not problem-solving.

State it as: *"The brute force is to try every pair / every subarray / every path, which is
O(n²)/O(2ⁿ). That's likely too slow given n ≤ 10⁵, so let me optimize."* Now you've justified the
need to optimize using the constraints.

---

## 5️⃣ OPTIMIZE — Moving From Brute Force to Optimal, Systematically

Optimization isn't luck. Run through this **checklist of leverage points**:

1. **Is there repeated work I can cache?** → memoization / dynamic programming.
2. **Am I re-scanning data I've already seen?** → a hashmap/set to remember in O(1).
3. **Is the data (or can it be) sorted?** → binary search or two pointers unlocks O(log n)/O(n).
4. **Am I recomputing a range sum/aggregate repeatedly?** → prefix sums.
5. **Am I sliding a window and redoing the whole window each time?** → sliding window (add new, remove old).
6. **Do I only need the top/bottom k, or a running min/max?** → heap / monotonic stack.
7. **Is there structure I'm ignoring** (sorted, monotonic, tree/graph shape, bounded value range)?
8. **Can I trade space for time** (precompute a lookup table)?

> The most common single move: **"I'm doing an O(n) inner search inside an O(n) loop → replace the
> inner search with an O(1) hashmap lookup → O(n²) becomes O(n)."** Internalize this one.

```
Brute force Two Sum:        for each i, scan all j  -> O(n^2)
Leverage point #2:          "I keep searching for target - nums[i]"
Optimization:               store each number in a map as I go; look up the complement in O(1)
Result:                     O(n) time, O(n) space
```

---

## 6️⃣ RECOGNIZE — Which Data Structure / Pattern to Reach For

Map the *shape of the ask* to a tool. (Full version: [pattern recognition guide](../25-cheatsheets/pattern-recognition-guide.md).)

| Signal in the problem | Reach for |
|------------------------|-----------|
| "Have I seen X / count of X / does X exist" | **HashMap / HashSet** |
| "Contiguous subarray/substring with property" | **Sliding window** (or **prefix sum**) |
| "Pair/triple in a sorted array" / "from both ends" | **Two pointers** |
| "Sorted input" / "find boundary" / "minimize the max" | **Binary search** |
| "kth largest/smallest" / "top k" / "running median" | **Heap** |
| "Next greater/smaller element" | **Monotonic stack** |
| "All subsets / permutations / combinations" | **Backtracking** |
| "Overlapping subproblems / optimal substructure" | **Dynamic programming** |
| "Shortest path / levels / spreading" (unweighted) | **BFS** |
| "Connected / reachable / explore everything" | **DFS / Union-Find** |
| "Prefix / autocomplete / word dictionary" | **Trie** |
| "Hierarchy / parent-child" | **Tree recursion** |
| "Intervals / meetings / overlaps" | **Sort by start + sweep** |

---

## 7️⃣ CODE & TEST — Then Talk Through It

- **Narrate as you code** (see below).
- **Code the optimal**, but keep it readable: meaningful names, small helper functions.
- **Test by hand** against the examples from step 3 — *especially the edge cases*. Trace variables
  line by line as if you were a debugger. Catching your own bug before the interviewer does is a big plus.

---

## 🗣️ What To Say Out Loud While Thinking (Interview Narration)

Interviewers grade *communication and problem-solving*, not just the final code. Narrate:

- **While reading:** *"Let me make sure I understand… the input is… the output is… can I assume…?"*
- **While planning:** *"The brute force is O(n²). Given n ≤ 10⁵ that's too slow, so I want O(n) or O(n log n). I notice I keep searching for a complement, which suggests a hashmap."*
- **While coding:** *"I'll keep a map from value to index. For each number I check if its complement is already in the map…"*
- **When stuck:** *"Let me re-examine my examples — what structure am I not exploiting?"* (Thinking out loud lets the interviewer nudge you.)
- **While testing:** *"Let me trace `[2,7,11,15]`, target 9… i=0, complement 7 not in map, store 2→0… i=1, complement 2 is in map → return [0,1]. Now the empty array edge case…"*

Silence is the enemy. A wrong idea spoken aloud invites a hint; a right idea spoken aloud earns credit.

---

## 🚩 Red Flags You're Going Down the Wrong Path

Pull up and rethink if you notice:

- **Your solution's complexity is worse than the constraints allow** (e.g., O(n²) when n ≤ 10⁶). The constraint is telling you to stop.
- **You're writing deeply nested loops/conditionals** and it keeps growing — usually a sign a data structure or pattern is missing.
- **You can't explain *why* your approach is correct** — if you can't justify it, it's probably wrong or you're pattern-matching blindly.
- **You're special-casing many inputs** — often means you haven't found the general insight.
- **You've been silent and coding for several minutes** with no plan — stop, step back, re-derive from an example.
- **Your code passes the normal case but you're hand-waving the edge cases** — that's where the bug (and the lost offer) hides.
- **You're trying to recall a memorized solution** instead of deriving it — if you can't recall it, derive it from brute force + a leverage point.

---

## 🧪 The Framework Applied End-to-End (mini-example)

**Problem:** Given an array and target, return indices of two numbers that sum to target.

1. **READ:** input = int array (unsorted, dupes possible); output = two indices; assume one solution.
2. **CONSTRAIN:** n ≤ 10⁵ → O(n²) too slow → aim for O(n).
3. **EXAMPLE:** `[2,7,11,15]`, t=9 → `[0,1]`. By hand I notice "for 2 I need 7."
4. **BRUTE FORCE:** every pair, O(n²). Too slow per constraints.
5. **OPTIMIZE:** leverage point #2 — I keep searching for the complement → hashmap → O(n).
6. **RECOGNIZE:** "have I seen the complement" → HashMap.
7. **CODE & TEST:**
   ```javascript
   function twoSum(nums, target) {
     const seen = new Map();              // value -> index
     for (let i = 0; i < nums.length; i++) {
       const need = target - nums[i];     // the complement I'm looking for
       if (seen.has(need)) return [seen.get(need), i];
       seen.set(nums[i], i);              // remember this number
     }
     return [];                           // (problem guarantees a solution)
   }
   ```
   Trace `[2,7,11,15]`, 9: i0 need7 (no), store 2→0; i1 need2 (yes!) → `[0,1]`. Edge: empty → `[]`. ✅

That's the whole game, every time. The patterns in the rest of this course are step 6's vocabulary;
this framework is how you *get* to step 6 under pressure.

---

## ✅ Key Takeaways

1. **READ → CONSTRAIN → EXAMPLE → BRUTE FORCE → OPTIMIZE → CODE → TEST.** Same process every problem.
2. **Constraints reveal the target complexity** — reverse-engineer the technique from `n`.
3. **Work examples by hand first** — the pattern usually reveals itself there.
4. **Always state brute force**, then optimize via a concrete leverage point (cache? hashmap? sort? prefix? window? heap?).
5. **Narrate constantly** — communication is graded.
6. **Watch for red flags** — complexity mismatch, runaway nesting, can't-explain-why, untested edge cases.

➡️ You've finished Foundations. Next: [02 · Arrays](../02-arrays/01-concepts-and-patterns.md). Use this framework on every problem from here on.
