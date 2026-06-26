# Recursion & the Call Stack

> Recursion is the gateway to trees, graphs, backtracking, and DP. If recursion feels like magic, this file makes it mechanical.

---

## 🥞 What is the Call Stack?

The **call stack** is the region of memory that tracks **which functions are currently running and
where to return when they finish**. Every time you call a function, the runtime pushes a **stack
frame** containing:
- The function's **parameters**,
- Its **local variables**,
- The **return address** (where execution resumes after this call).

When a function returns, its frame is **popped** off, and control goes back to the caller.

```
function a() { b(); }
function b() { c(); }
function c() { /* do work */ }

a() called:

  push a()        push b()        push c()        c returns      b returns     a returns
  +------+        +------+        +------+        +------+        +------+      +------+
  | a()  |        | b()  |        | c()  | <-top  | b()  | <-top  | a()  |<-top |(empty)|
  +------+        | a()  |        | b()  |        | a()  |        +------+      +------+
                  +------+        | a()  |        +------+
                                  +------+
```

This is a **stack** (LIFO): the last function called is the first to finish. Recursion is just a
function that calls **itself**, stacking frames of the same function.

---

## 🔁 How a Recursive Call Builds Up and Unwinds

Consider `factorial(4)`:

```javascript
function factorial(n) {
  if (n <= 1) return 1;            // base case
  return n * factorial(n - 1);     // recursive case
}
```

**Build-up phase** (calls stack up, *nothing computed yet* — each waits on the one below):
```
factorial(4) = 4 * factorial(3)        <- frame waiting
factorial(3) = 3 * factorial(2)        <- frame waiting
factorial(2) = 2 * factorial(1)        <- frame waiting
factorial(1) = 1                       <- BASE CASE hit, returns 1
```

**Unwind phase** (base case returns, results bubble back up, multiplications resolve):
```
factorial(1) -> 1
factorial(2) -> 2 * 1   = 2
factorial(3) -> 3 * 2   = 6
factorial(4) -> 4 * 6   = 24   ✅
```

The deepest the stack gets is `n` frames → **O(n) space** (see space-complexity file). The work
happens *on the way back up* (during unwinding) for this example.

---

## 🎯 Base Case and Recursive Case — How to Identify Them

Every correct recursion needs **both**:

1. **Base case** — the smallest input(s) you can answer **directly, without recursing**. It stops
   the recursion. *Missing or wrong base case → infinite recursion → stack overflow.*
2. **Recursive case** — solve the problem by **calling yourself on a smaller input** and combining
   the result.

> The golden rule: **every recursive call must move strictly toward the base case.** If the input
> doesn't shrink, you loop forever.

### How to find them — ask three questions
1. **What's the simplest input I can answer immediately?** → that's your base case.
   (Empty array → return 0; single node → return it; `n == 0` → return 1.)
2. **How can I express the answer for `n` using the answer for a smaller input?** → recurrence.
3. **Does each call get closer to the base case?** → guarantees termination.

```javascript
// Sum of an array, recursively
function sum(arr, i = 0) {
  if (i === arr.length) return 0;        // base: nothing left -> 0
  return arr[i] + sum(arr, i + 1);       // recursive: this element + sum of the rest
}
// Each call increases i -> moves toward the base case i === arr.length. ✅
```

---

## 💥 Stack Overflow — Cause and Cure

A **stack overflow** happens when recursion goes **too deep**, exhausting the call stack's limited
memory (a few MB → roughly 10,000–15,000 frames in JS, engine-dependent).

**Causes:**
- **No base case** or a base case that's never reached:
  ```javascript
  function bad(n) { return bad(n - 1); } // never stops -> RangeError: Maximum call stack size exceeded
  ```
- **Recursion that doesn't shrink the input** (e.g., forgetting `n - 1`).
- **Legitimately deep recursion** on large inputs (e.g., recursing over a 1,000,000-element list).

**Cures:**
1. **Verify the base case is reachable** and the input strictly shrinks.
2. **Convert to iteration** using an explicit stack or a loop (see below and file 06).
3. **Increase the depth budget** is *not* generally possible in browsers; restructure instead.
4. For deep-but-linear recursion, an **iterative** version avoids the stack entirely.

---

## 🔄 Converting Recursion to Iteration

Two main strategies:

### A) Linear recursion → simple loop
If the recursion just walks one path (like `factorial`), a loop replaces it directly:
```javascript
// Recursive
function factR(n) { return n <= 1 ? 1 : n * factR(n - 1); }

// Iterative — O(1) stack space
function factI(n) {
  let acc = 1;
  for (let i = 2; i <= n; i++) acc *= i;
  return acc;
}
```

### B) Branching recursion → explicit stack
If the recursion branches (like tree traversal), simulate the call stack with an array:
```javascript
// Recursive DFS
function dfs(node) {
  if (!node) return;
  console.log(node.val);
  dfs(node.left);
  dfs(node.right);
}

// Iterative DFS using an explicit stack
function dfsIter(root) {
  if (!root) return;
  const stack = [root];                  // our own "call stack"
  while (stack.length) {
    const node = stack.pop();
    console.log(node.val);
    // push right first so left is processed first (LIFO)
    if (node.right) stack.push(node.right);
    if (node.left) stack.push(node.left);
  }
}
```
The explicit-stack version uses **heap** memory (the array) instead of the **call stack**, so it
won't overflow even for very deep trees.

---

## 🪜 Tail Recursion Explained

A **tail-recursive** call is one where the recursive call is the **very last thing** the function
does — there's no pending work (like a multiplication) waiting for the result.

```javascript
// NOT tail-recursive: after factR(n-1) returns, we still must multiply by n
function factR(n) { return n <= 1 ? 1 : n * factR(n - 1); }

// Tail-recursive: the call is the last action; result is carried in an accumulator
function factTail(n, acc = 1) {
  if (n <= 1) return acc;
  return factTail(n - 1, acc * n);  // nothing left to do after this returns
}
```

In languages with **tail-call optimization (TCO)**, the engine reuses the current frame instead of
pushing a new one → O(1) stack space. **Caveat for JS:** the spec includes TCO, but **V8 (Chrome/
Node) does not implement it**, so deep tail recursion *still* overflows in practice. Treat tail
recursion as a conceptual tool; for guaranteed O(1) stack in JS, **write a loop**.

---

## 🧠 Memoization — An Intro to Dynamic Programming

Naive recursion often **recomputes the same subproblem** many times. **Memoization** caches each
result the first time it's computed, turning exponential work into linear.

```javascript
// Naive: O(2^n) — fib(5) recomputes fib(2) three times, etc.
function fib(n) {
  if (n <= 1) return n;
  return fib(n - 1) + fib(n - 2);
}

// Memoized: O(n) — each fib(k) computed once, then reused
function fibMemo(n, memo = new Map()) {
  if (n <= 1) return n;
  if (memo.has(n)) return memo.get(n);          // cache hit -> O(1)
  const result = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
  memo.set(n, result);                          // cache it
  return result;
}
```

The recursion tree for naive `fib(5)` (notice the repeats):
```
                fib(5)
              /        \
          fib(4)       fib(3)
          /    \        /    \
      fib(3)  fib(2)  fib(2) fib(1)   <- fib(3), fib(2) computed multiple times
      ...
```
Memoization prunes every repeated subtree to a single O(1) lookup. This **"recursion + cache"** is
**top-down dynamic programming** — you'll formalize it in the DP folder. The mental leap from
"recursion" to "recursion that remembers" is the whole game in a third of FAANG hard problems.

---

## ✅ Key Takeaways

1. The **call stack** stores one frame per active function call; recursion stacks frames of itself.
2. Recursion needs a **reachable base case** + a **recursive case that shrinks the input**.
3. Recursion costs **O(depth)** stack space — too deep → **stack overflow**.
4. Convert to iteration with a **loop** (linear) or an **explicit stack** (branching).
5. **JS does not optimize tail calls** in practice — use loops for guaranteed O(1) stack.
6. **Memoization** caches subproblem results → the bridge from recursion to dynamic programming.

➡️ Next: [06 · Iteration vs Recursion](./06-iteration-vs-recursion.md)
