# Stacks — Concepts & Patterns

## 🧭 What is a Stack?

A **stack** is a **LIFO** (Last-In, First-Out) collection: the last item pushed is the first popped.
You can only touch the **top**. In JavaScript a plain array *is* a stack — `push` and `pop` are O(1)
amortized.

```javascript
const stack = [];
stack.push(1); stack.push(2); // [1, 2], top = 2
stack.pop();                  // 2, stack = [1]
stack[stack.length - 1];      // peek the top without removing
```

The call stack of recursion (folder 05) is literally a stack — which is why any recursion can be
rewritten with an explicit stack.

---

## 🖥️ How it works in memory

Backed by a contiguous array, a stack only ever adds/removes at the **end** — so no element
shifting is needed, giving O(1) push/pop (amortized, with occasional resize like a dynamic array).

```
push 10, push 20, push 30:

  index: 0   1   2          top points here ↓
        +---+---+---+
        |10 |20 |30 |   <- push/pop happen at the end only -> O(1)
        +---+---+---+
                ^ top (length-1)

pop -> remove index 2 (no shifting of 10, 20). Contrast with a queue's shift() = O(n).
```

**Why O(1):** appending/removing at the tail is just adjusting the length and writing one slot — no
reindexing. (Compare: removing from the *front* would be O(n), which is why a naive array is a bad
queue but a great stack.)

---

## ⚙️ Core Operations & Complexity

| Operation | Time | Space | Why |
|-----------|------|-------|-----|
| `push` | O(1) amort. | O(1) | Append at tail; occasional resize |
| `pop` | O(1) | O(1) | Remove tail, no shifting |
| `peek`/`top` | O(1) | O(1) | Read last element |
| `isEmpty`/`size` | O(1) | O(1) | Check length |
| Search | O(n) | O(1) | Must scan |
| Space (n items) | — | O(n) | Stores all elements |

---

## 🍎 Analogy

A stack is a **pile of plates**. You add a clean plate on top and take the top plate to use — you
never pull one from the middle or bottom. The plate you grab is always the one you put down *most
recently* (LIFO). Undo history, the browser back button, and nested-parenthesis matching all behave
exactly like this plate pile.

---

## 🔍 Pattern Recognition — When to Use This

### Trigger words & phrases
- "**matching / balanced** parentheses/brackets/tags" → stack of openers.
- "**most recent** / undo / back" → stack.
- "**nested** structure" (decode string, calculator) → stack to hold outer context.
- "**next greater / smaller** element" → **monotonic stack** (folder 24).
- "evaluate **postfix / RPN**" or convert expressions → operand stack.
- "valid order" / "simulate collisions" (asteroids) → stack.
- "iterative DFS" → explicit stack replacing recursion.

### Problem shape signals
- You need to **remember things in reverse order of arrival** and process the most recent first.
- There's **nesting** and you must return to an outer context after finishing an inner one.
- You're matching/pairing items as you scan.

### Decision flowchart
```mermaid
flowchart TD
    A[Problem] --> B{Matching/balancing pairs or nesting?}
    B -->|Yes| C[Stack: push openers, match on closers]
    B -->|No| D{Need next greater/smaller element?}
    D -->|Yes| E[Monotonic Stack (folder 24)]
    D -->|No| F{Evaluate/parse an expression?}
    F -->|Yes| G[Operand/operator stack]
    F -->|No| H{Process most-recent-first / undo / simulate?}
    H -->|Yes| I[Plain LIFO stack]
    H -->|No| J{Convert recursion to iteration?}
    J -->|Yes| K[Explicit stack DFS]
```

---

## 🧩 Core Patterns in This Topic

### 1. Matching / Balancing
- **When:** valid parentheses, remove invalid brackets, validate nesting.
- **Template:** push opener; on a closer, check the top matches and pop.
  ```javascript
  const pairs = { ')': '(', ']': '[', '}': '{' };
  for (const c of s) {
    if (c in pairs) { if (stack.pop() !== pairs[c]) return false; }
    else stack.push(c);
  }
  return stack.length === 0;
  ```

### 2. Monotonic Stack (next greater/smaller)
- **When:** "next/previous greater or smaller element," histogram, temperatures.
- **Idea:** keep the stack increasing or decreasing; pop while the invariant breaks (folder 24).

### 3. Expression Evaluation
- **When:** RPN, basic calculator, decode string.
- **Idea:** push operands/contexts; on an operator/closer, pop and combine.

### 4. Two Stacks for Aggregates
- **When:** Min Stack (track min in O(1)), queue-from-stacks.
- **Idea:** a second stack mirrors an auxiliary value (the running minimum).

### 5. Explicit-Stack DFS
- **When:** iterative tree/graph traversal to avoid recursion depth.
- **Idea:** push children; pop and process (folder 14/18).

### 6. Simulation
- **When:** asteroid collisions, car fleet — process events with stack interactions.

---

## 🔧 JavaScript Implementation (Stack + Min Stack)

```javascript
// Array-backed stack — JS arrays already do this; shown for clarity.
class Stack {
  constructor() { this.items = []; }
  push(x) { this.items.push(x); }        // O(1) amortized
  pop() { return this.items.pop(); }     // O(1)
  peek() { return this.items[this.items.length - 1]; }
  isEmpty() { return this.items.length === 0; }
  size() { return this.items.length; }
}

// Min Stack — O(1) push/pop/top/getMin using a paired min stack.
class MinStack {
  constructor() { this.stack = []; this.mins = []; } // mins[i] = min of stack[0..i]
  push(x) {
    this.stack.push(x);
    const min = this.mins.length ? Math.min(x, this.mins[this.mins.length - 1]) : x;
    this.mins.push(min);                 // remember the min "so far"
  }
  pop() { this.mins.pop(); return this.stack.pop(); }
  top() { return this.stack[this.stack.length - 1]; }
  getMin() { return this.mins[this.mins.length - 1]; } // O(1)
}
```

---

## ⚠️ Common Mistakes & Pitfalls

1. **Popping an empty stack.** `[].pop()` returns `undefined`, which can silently pass a comparison. Check `stack.length` first (e.g., in parentheses matching, an early closer with an empty stack means invalid).

2. **Using `shift()` thinking it's a stack op.** `shift()` removes from the *front* and is O(n). Stacks use `push`/`pop` (the tail).

3. **Forgetting to check the stack is empty at the end** (balanced-parentheses must finish empty; leftover openers = invalid).

4. **Mismatched pair logic.** Map each closer to its opener and verify on pop — don't just count.

5. **Mutating the stack while iterating it.**

6. **Confusing monotonic-increasing vs decreasing.** "Next greater" uses a decreasing stack (pop smaller); "next smaller" uses increasing. Get the direction right (folder 24).

---

## 🔗 How This Connects to Other Topics

- **Monotonic Stack** — the specialized "next greater/smaller" pattern (folder 24).
- **Queues** — implement a queue with two stacks (folder 10).
- **Recursion** — the call stack; iterative DFS replaces recursion with an explicit stack (folders 05, 14).
- **Trees/Graphs** — iterative traversals (folders 14, 18).
- **Strings** — decode/parse/evaluate expressions (folder 03).

---

## 📚 Prerequisites

- [Arrays — Concepts](../02-arrays/01-concepts-and-patterns.md) — the backing structure.
- [Recursion & the Call Stack](../01-foundations/05-recursion-and-call-stack.md).

➡️ Practice: [02 · Interview Questions](./02-interview-questions.md)
