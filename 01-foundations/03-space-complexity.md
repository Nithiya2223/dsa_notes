# Space Complexity

> Interviewers almost always ask "and the space complexity?" right after time. Many "optimal" solutions trade memory for speed — knowing the tradeoff is what separates a good answer from a great one.

---

## 📦 What Counts as Space?

Space complexity measures **how much extra memory your algorithm needs as input grows**. There
are two distinct buckets, and conflating them is a common interview mistake:

| Type | What it is | Counted? |
|------|-----------|----------|
| **Input space** | Memory already taken by the input you were given | Usually **NOT** counted |
| **Auxiliary space** | Extra memory **your algorithm allocates** to do its work | **YES** — this is what "space complexity" usually means |

> When someone asks for "O(1) space," they mean **O(1) auxiliary space** — you may read/modify the
> input, but you can only use a constant amount of *extra* memory beyond it.

```javascript
function sum(arr) {        // input space: O(n) (the array) — given, not counted
  let total = 0;           // auxiliary: O(1) — one extra variable
  for (const x of arr) total += x;
  return total;
}
// Space complexity: O(1) auxiliary
```

```javascript
function doubled(arr) {
  const out = [];                  // auxiliary: O(n) — a new array we allocate
  for (const x of arr) out.push(x * 2);
  return out;
}
// Space complexity: O(n) auxiliary
```

---

## 🧮 Counting Auxiliary Space

Add up everything your algorithm allocates as a function of `n`:

- A few scalar variables (`i`, `sum`, `max`) → **O(1)**.
- A new array/hashmap/set holding up to `n` items → **O(n)**.
- A 2D table of size `n × m` → **O(n·m)**.
- A hashmap that could hold every distinct element → **O(n)** worst case.

```javascript
function twoSum(nums, target) {
  const seen = new Map();          // can hold up to n entries -> O(n) auxiliary
  for (let i = 0; i < nums.length; i++) {
    const need = target - nums[i];
    if (seen.has(need)) return [seen.get(need), i];
    seen.set(nums[i], i);
  }
}
// Time O(n), Space O(n). The classic time/space tradeoff vs the O(n^2)/O(1) brute force.
```

---

## 🥞 Call Stack Space in Recursion

**This is the most-missed source of space.** Every recursive call pushes a **frame** onto the
call stack (parameters, locals, return address). That stack memory counts toward space complexity.

> Recursion depth = call stack space. A recursion that goes `d` levels deep uses **O(d)** space,
> even if it allocates no arrays.

```javascript
function factorial(n) {
  if (n <= 1) return 1;          // base case
  return n * factorial(n - 1);   // one pending frame per level
}
```

```
factorial(4) call stack (grows down, then unwinds):

  | factorial(4) |  waiting for factorial(3)
  | factorial(3) |  waiting for factorial(2)
  | factorial(2) |  waiting for factorial(1)
  | factorial(1) |  returns 1  -> unwinds back up
  +--------------+
  depth = n  ->  O(n) space on the call stack
```

So `factorial(n)` is **O(n) space** even though it never allocates an array — purely from the
stack frames. The iterative version is **O(1) space**:

```javascript
function factorialIter(n) {
  let result = 1;
  for (let i = 2; i <= n; i++) result *= i; // no stack growth
  return result;
}
```

### Recursion tree depth vs total calls
Be careful: space is the **maximum depth** of the recursion at any one time, **not** the total
number of calls.
```javascript
function fib(n) {
  if (n <= 1) return n;
  return fib(n - 1) + fib(n - 2);
}
// Time:  O(2^n)  (total calls explode)
// Space: O(n)    (deepest single path down the tree is length n)
```
At any instant only one root-to-leaf path is "live" on the stack, and the longest such path is `n`.

---

## 🔧 In-Place Algorithms

An **in-place** algorithm transforms the input using only **O(1) auxiliary space** (a few
variables), mutating the given structure rather than building a new one.

```javascript
// In-place reverse — O(1) extra space
function reverseInPlace(arr) {
  let l = 0, r = arr.length - 1;
  while (l < r) {
    [arr[l], arr[r]] = [arr[r], arr[l]]; // swap, no new array
    l++; r--;
  }
  return arr;
}

// NOT in-place — O(n) extra space
function reverseCopy(arr) {
  const out = [];
  for (let i = arr.length - 1; i >= 0; i--) out.push(arr[i]);
  return out;
}
```

In-place is prized when memory is tight or when the interviewer explicitly asks for O(1) space
(e.g., *Move Zeroes*, *Rotate Array*, *Sort Colors*). The cost is that you destroy/modify the
original input.

---

## ⚖️ The Space–Time Tradeoff

You can very often **spend memory to save time**, or **spend time to save memory**. Recognizing
which the problem wants is a core interview skill.

| Problem | Save time (more space) | Save space (more time) |
|---------|------------------------|------------------------|
| Two Sum | HashMap → O(n) time, O(n) space | Sort + two pointers → O(n log n) time, O(1) space |
| Fibonacci | Memo array → O(n) time, O(n) space | Two rolling variables → O(n) time, O(1) space |
| Dedup | Set → O(n) time, O(n) space | Sort then scan → O(n log n) time, O(1) space |
| Count frequency | HashMap → O(1) lookups | Re-scan each time → O(n) per query |

```javascript
// Memoized fib: O(n) time, O(n) space
function fibMemo(n, memo = {}) {
  if (n <= 1) return n;
  if (memo[n] !== undefined) return memo[n];
  return memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
}

// Rolling fib: O(n) time, O(1) space — only keep the last two values
function fibSpaceOptimal(n) {
  if (n <= 1) return n;
  let prev = 0, curr = 1;
  for (let i = 2; i <= n; i++) {
    [prev, curr] = [curr, prev + curr];
  }
  return curr;
}
```

The "DP space optimization" trick (keeping only the last row/column instead of the full table)
shows up constantly in dynamic programming — it's this same tradeoff.

---

## 🧠 How to Calculate Space for Recursive Algorithms

Two contributors, **add them up**:

1. **Call stack depth** → O(max recursion depth).
2. **Extra data structures** allocated (arrays, maps, the result being built).

### Example: subsets (backtracking)
```javascript
function subsets(nums) {
  const res = [];
  const path = [];                 // reused; max length n -> O(n)
  function backtrack(start) {
    res.push([...path]);           // copies path into result
    for (let i = start; i < nums.length; i++) {
      path.push(nums[i]);
      backtrack(i + 1);            // recursion depth up to n -> O(n) stack
      path.pop();
    }
  }
  backtrack(0);
  return res;
}
```
- **Call stack:** depth up to `n` → O(n).
- **`path` buffer:** up to `n` → O(n).
- **Output `res`:** holds 2ⁿ subsets → O(n · 2ⁿ) if you count the output.

> Interview nuance: the **output** is often *excluded* from auxiliary space (you have to return it).
> So we'd say "**O(n) auxiliary space**, not counting the output." Always state your assumption.

### General recipe
```
Total space = O(recursion depth)            [call stack]
            + O(size of extra structures)   [maps, buffers]
            + O(output size)                [usually stated separately]
```

---

## ✅ Key Takeaways

1. Space complexity = **auxiliary** (extra) memory, growth vs input size. Input space is usually excluded.
2. **Recursion costs stack space equal to its maximum depth** — the most common blind spot.
3. **In-place** = O(1) auxiliary space by mutating the input.
4. The **space–time tradeoff** is everywhere: hashmaps, memoization, rolling variables.
5. For recursion: **call-stack depth + extra structures (+ output if counted)**.
6. Always **state whether you're counting the output** when you quote space complexity.

➡️ Next: [04 · Big-O Cheatsheet](./04-big-o-cheatsheet.md)
