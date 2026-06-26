# Stacks — Advanced Topics & Extras

## 🚀 Advanced Patterns

### 1. Monotonic Stack (deep dive in folder 24)
The most important "advanced" stack pattern: maintain a stack whose values are strictly increasing
or decreasing to answer "next/previous greater/smaller" in O(n). Powers Daily Temperatures, Largest
Rectangle, Trapping Rain Water (stack variant), Stock Span, Remove K Digits.

### 2. Two stacks for amortized structures
- **Queue from two stacks** (folder 10): `in` and `out` stacks → amortized O(1) dequeue.
- **Min/Max Stack**: a paired stack of running extrema → O(1) getMin.

### 3. Stack of contexts (nested parsing)
Save outer state on a stack when entering a nested scope (parentheses, brackets, recursion frames),
restore on exit. Basic Calculator, Decode String, expression parsers.

### 4. Explicit-stack DFS (avoid recursion limits)
Convert recursive tree/graph DFS into iteration with an explicit stack to handle very deep inputs
without stack overflow (folders 14, 18).

### 5. Stack-based backtracking & simulation
Asteroid Collision, validate stack sequences (LC 946), simulate undo/redo, and matching-based
problems all model state transitions with a LIFO stack.

---

## 🧠 Edge Cases to Always Check

- **Empty input** → often a valid/zero answer; guard `stack.pop()` on empty.
- **Unbalanced closers** (more `)` than `(`) → early invalid; check empty before popping.
- **Leftover openers** at the end → invalid for balancing problems.
- **Single element / all same** → monotonic stack still flushes via a sentinel.
- **Integer parsing across multiple digits** (`num = num*10 + d`) — accumulate before pushing.
- **Negative numbers / division truncation** in calculators (`Math.trunc` toward zero).
- **Sentinel flush** (push a 0-height bar / process index n) so the stack empties at the end (histogram).

---

## 🔗 Hybrid Problems

1. **Largest Rectangle / Daily Temperatures** = Stack + Monotonic invariant (folder 24).
2. **Trapping Rain Water** = Stack *or* Two Pointers (folders 02, 24).
3. **Implement Queue using Stacks** = Stack + amortized analysis (folder 10).
4. **Iterative Tree Traversals** = Stack + Trees (folder 14).
5. **Basic Calculator / Decode String** = Stack + String parsing (folder 03).
6. **Min Stack** = Stack + auxiliary aggregate.

---

## 🎯 Google / Meta / Amazon Specific Patterns

- **Google:** Largest Rectangle in Histogram, Basic Calculator, monotonic-stack problems — expects O(n) and a clear invariant explanation.
- **Meta:** Valid Parentheses, Min Stack, Decode String, Asteroid Collision — fast and clean.
- **Amazon:** Daily Temperatures, RPN, Car Fleet, Min Stack — practical simulation/parsing with edge cases.

---

## ⏱️ Time Management in Interviews

- **Clarify (1 min):** input alphabet (which brackets?), can it be empty/malformed, integer ranges.
- **Recognize fast:** matching → stack of openers; next-greater → monotonic stack; nesting → context stack.
- **State the invariant out loud** for monotonic stacks: "I keep the stack decreasing; when I see a bigger value I pop and that's its 'next greater'."
- **Test:** empty, unbalanced, single element, sentinel flush.

---

## 📝 Template to Memorize

**Matching stack:**
```javascript
const stack = [], pairs = { ')':'(', ']':'[', '}':'{' };
for (const c of s) {
  if (c in pairs) { if (stack.pop() !== pairs[c]) return false; }
  else stack.push(c);
}
return stack.length === 0;
```

**Monotonic stack (next greater):**
```javascript
const stack = []; // indices, decreasing values
for (let i = 0; i < arr.length; i++) {
  while (stack.length && arr[i] > arr[stack.at(-1)]) {
    const j = stack.pop();
    // arr[i] is the next greater element for index j
  }
  stack.push(i);
}
```

---

## 🔄 Similar Topics — How to Distinguish

| Situation | Stack? | Use instead | Why |
|-----------|--------|-------------|-----|
| process **most recent first** / nesting / matching | ✅ stack | queue | LIFO matches the access order |
| process **oldest first** / level order / BFS | ❌ | **queue** | FIFO needed |
| next greater/smaller, histogram spans | ✅ **monotonic** stack | plain stack | invariant gives O(n) |
| need min/max alongside LIFO in O(1) | ✅ **two stacks** | single stack | track running extremum |
| random access by index | ❌ | **array** | stacks only expose the top |

> Rule: **matching/nesting/most-recent → stack; next greater/smaller → monotonic stack; oldest-first → queue.**

➡️ Next module: [10 · Queues](../10-queues/01-concepts-and-patterns.md)
