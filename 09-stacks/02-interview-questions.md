# Stacks — Interview Questions

## 📊 Problem Difficulty Map

| # | Problem | Difficulty | Companies | Pattern Used |
|---|---------|------------|-----------|--------------|
| 1 | Valid Parentheses | Easy | Amazon, Meta, Google | Matching stack |
| 2 | Min Stack | Medium | Amazon, Meta | Paired min stack |
| 3 | Evaluate Reverse Polish Notation | Medium | Amazon, LinkedIn | Operand stack |
| 4 | Generate Parentheses | Medium | Amazon, Meta | Backtracking (+stack idea) |
| 5 | Daily Temperatures | Medium | Amazon, Google | Monotonic stack |
| 6 | Car Fleet | Medium | Amazon, Google | Sort + stack |
| 7 | Largest Rectangle in Histogram | Hard | Amazon, Google | Monotonic stack |
| 8 | Basic Calculator | Hard | Google, Meta | Stack of signs/contexts |
| 9 | Decode String | Medium | Amazon, Google | Nested context stack |
| 10 | Asteroid Collision | Medium | Amazon, Meta | Simulation stack |

---

## Problems

---

### 1. Valid Parentheses
**Difficulty:** Easy · **Asked at:** Amazon, Meta, Google · **LeetCode #:** 20

#### 📋 Problem Statement
Given a string of `()[]{}`, decide if all brackets are correctly matched and nested.

#### 🔍 Pattern Recognition
- "balanced brackets" → **stack**: push openers, match+pop on closers.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(n).
```javascript
function solveOptimal(s) {
  const stack = [];
  const pairs = { ')': '(', ']': '[', '}': '{' };
  for (const c of s) {
    if (c in pairs) {
      if (stack.pop() !== pairs[c]) return false; // top must be the matching opener
    } else stack.push(c);
  }
  return stack.length === 0;                       // nothing left unmatched
}
```

#### 🧪 Walkthrough
`"([])"`: push (, [, on ] pop [ ✓, on ) pop ( ✓ → empty → true.

#### 🔁 Variations & Follow-ups
- Min Add to Make Valid (LC 921), Longest Valid Parentheses (LC 32, DP/stack).

---

### 2. Min Stack
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 155

#### 📋 Problem Statement
Stack supporting push/pop/top and `getMin` all in O(1).

#### 🔍 Pattern Recognition
- "track the min in O(1)" → a **parallel stack of running minimums**.

#### ⚡ Optimized Approach
**Complexity:** O(1) per op, O(n) space.
```javascript
class MinStack {
  constructor() { this.stack = []; this.mins = []; }
  push(x) {
    this.stack.push(x);
    this.mins.push(this.mins.length ? Math.min(x, this.mins.at(-1)) : x);
  }
  pop() { this.mins.pop(); return this.stack.pop(); }
  top() { return this.stack.at(-1); }
  getMin() { return this.mins.at(-1); }
}
```

#### 🧪 Walkthrough
push -2,0,-3 → mins [-2,-2,-3]; getMin → -3; pop → mins [-2,-2]; getMin → -2.

#### 🔁 Variations & Follow-ups
- Store `(value, minSoFar)` pairs in one stack instead of two.

---

### 3. Evaluate Reverse Polish Notation
**Difficulty:** Medium · **Asked at:** Amazon, LinkedIn · **LeetCode #:** 150

#### 📋 Problem Statement
Evaluate an arithmetic expression in postfix notation.

#### 🔍 Pattern Recognition
- "postfix evaluation" → **operand stack**: on an operator, pop two, combine, push result.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(n).
```javascript
function solveOptimal(tokens) {
  const stack = [];
  const ops = {
    '+': (a, b) => a + b, '-': (a, b) => a - b,
    '*': (a, b) => a * b, '/': (a, b) => Math.trunc(a / b), // truncate toward zero
  };
  for (const t of tokens) {
    if (t in ops) { const b = stack.pop(), a = stack.pop(); stack.push(ops[t](a, b)); }
    else stack.push(Number(t));
  }
  return stack.pop();
}
```

#### 🧪 Walkthrough
`["2","1","+","3","*"]` → (2+1)=3, then 3*3=9.

#### 🔁 Variations & Follow-ups
- Infix calculator (problem 8) needs operator precedence handling.

---

### 4. Generate Parentheses
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 22

#### 📋 Problem Statement
Generate all valid combinations of `n` pairs of parentheses.

#### 🔍 Pattern Recognition
- "all valid combinations" → **backtracking** with open/close counts (the validity is a stack invariant).

#### ⚡ Optimized Approach
**Complexity:** Time O(4ⁿ/√n) (Catalan), Space O(n).
```javascript
function solveOptimal(n) {
  const res = [];
  const backtrack = (cur, open, close) => {
    if (cur.length === 2 * n) { res.push(cur); return; }
    if (open < n) backtrack(cur + '(', open + 1, close);          // can open more
    if (close < open) backtrack(cur + ')', open, close + 1);       // can close only if unmatched open exists
  };
  backtrack('', 0, 0);
  return res;
}
```

#### 🧪 Walkthrough
n=2 → `["(())", "()()"]`.

#### 🔁 Variations & Follow-ups
- Deeper backtracking treatment in folder 11.

---

### 5. Daily Temperatures
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 739

#### 📋 Problem Statement
For each day, how many days until a warmer temperature (0 if none).

#### 🔍 Pattern Recognition
- "next greater (warmer) element" → **monotonic decreasing stack of indices**.

#### 🐌 Brute Force
For each day scan forward → O(n²).

#### ⚡ Optimized Approach
**Key Insight:** keep a stack of indices with decreasing temperatures; when a warmer day arrives, pop and record the gap.
**Complexity:** Time O(n), Space O(n).
```javascript
function solveOptimal(temps) {
  const res = new Array(temps.length).fill(0);
  const stack = []; // indices, decreasing temperature
  for (let i = 0; i < temps.length; i++) {
    while (stack.length && temps[i] > temps[stack.at(-1)]) {
      const j = stack.pop();
      res[j] = i - j;     // days until warmer
    }
    stack.push(i);
  }
  return res;
}
```

#### 🧪 Walkthrough
`[73,74,75,71,69,72,76,73]` → `[1,1,4,2,1,1,0,0]`.

#### 🔁 Variations & Follow-ups
- Next Greater Element I/II (folder 24).

---

### 6. Car Fleet
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 853

#### 📋 Problem Statement
Cars at positions with speeds head to a target; a faster car catching a slower one forms a fleet at the slower speed. How many fleets arrive?

#### 🔍 Pattern Recognition
- "merging based on arrival time, from the front" → sort by position descending, **stack of arrival times**.

#### ⚡ Optimized Approach
**Key Insight:** compute each car's time-to-target; process from closest to target; a car that arrives no later than the fleet ahead joins it (no new fleet).
**Complexity:** Time O(n log n), Space O(n).
```javascript
function solveOptimal(target, position, speed) {
  const cars = position.map((p, i) => [p, (target - p) / speed[i]]);
  cars.sort((a, b) => b[0] - a[0]);   // closest to target first
  const stack = [];                   // arrival times of fleet leaders
  for (const [, time] of cars) {
    if (!stack.length || time > stack.at(-1)) stack.push(time); // forms a new fleet
    // else it catches the fleet ahead → merges, no push
  }
  return stack.length;
}
```

#### 🧪 Walkthrough
target=12, pos `[10,8,0,5,3]`, speed `[2,4,1,1,3]` → **3** fleets.

#### 🔁 Variations & Follow-ups
- The stack effectively tracks distinct fleet arrival times.

---

### 7. Largest Rectangle in Histogram
**Difficulty:** Hard · **Asked at:** Amazon, Google · **LeetCode #:** 84

#### 📋 Problem Statement
Largest rectangle area in a histogram of bar heights.

#### 🔍 Pattern Recognition
- "largest rectangle / span bounded by smaller bars" → **monotonic increasing stack of indices**.

#### ⚡ Optimized Approach
**Key Insight:** keep indices of increasing heights; when a shorter bar appears, pop and compute the area with the popped bar as the limiting height, width spanning to the new boundary.
**Complexity:** Time O(n), Space O(n).
```javascript
function solveOptimal(heights) {
  const stack = []; // indices, increasing heights
  let best = 0;
  for (let i = 0; i <= heights.length; i++) {
    const h = i === heights.length ? 0 : heights[i]; // sentinel flushes stack
    while (stack.length && heights[stack.at(-1)] >= h) {
      const height = heights[stack.pop()];
      const width = stack.length ? i - stack.at(-1) - 1 : i;
      best = Math.max(best, height * width);
    }
    stack.push(i);
  }
  return best;
}
```

#### 🧪 Walkthrough
`[2,1,5,6,2,3]` → max area **10** (bars 5 and 6 over width 2).

#### 🔁 Variations & Follow-ups
- Maximal Rectangle (LC 85): run this per row over a built-up histogram.

---

### 8. Basic Calculator
**Difficulty:** Hard · **Asked at:** Google, Meta · **LeetCode #:** 224

#### 📋 Problem Statement
Evaluate a string with `+`, `-`, parentheses, non-negative integers.

#### 🔍 Pattern Recognition
- "nested parentheses with signs" → **stack saving (result, sign) at each `(`**.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(n).
```javascript
function solveOptimal(s) {
  let result = 0, sign = 1, num = 0;
  const stack = [];
  for (const c of s) {
    if (c >= '0' && c <= '9') num = num * 10 + (c.charCodeAt(0) - 48);
    else if (c === '+') { result += sign * num; num = 0; sign = 1; }
    else if (c === '-') { result += sign * num; num = 0; sign = -1; }
    else if (c === '(') { stack.push(result); stack.push(sign); result = 0; sign = 1; }
    else if (c === ')') {
      result += sign * num; num = 0;
      result *= stack.pop();        // the sign before the '('
      result += stack.pop();        // the result before the '('
    }
  }
  return result + sign * num;
}
```

#### 🧪 Walkthrough
`"(1+(4+5+2)-3)+(6+8)"` → 23.

#### 🔁 Variations & Follow-ups
- Calculator II (LC 227, ×/÷ precedence), Calculator III (LC 772, both + parens).

---

### 9. Decode String
**Difficulty:** Medium · **Asked at:** Amazon, Google · **LeetCode #:** 394

#### 📋 Problem Statement
Decode strings like `"3[a2[c]]"` → `"accaccacc"`.

#### 🔍 Pattern Recognition
- "nested repetition" → **stacks of counts and partial strings**.

#### ⚡ Optimized Approach
**Complexity:** Time O(output), Space O(depth).
```javascript
function solveOptimal(s) {
  const numStack = [], strStack = [];
  let cur = '', num = 0;
  for (const c of s) {
    if (c >= '0' && c <= '9') num = num * 10 + (c.charCodeAt(0) - 48);
    else if (c === '[') { numStack.push(num); strStack.push(cur); num = 0; cur = ''; }
    else if (c === ']') { const k = numStack.pop(); cur = strStack.pop() + cur.repeat(k); }
    else cur += c;
  }
  return cur;
}
```

#### 🧪 Walkthrough
`"3[a2[c]]"`: inner `2[c]`→"cc", then `a`+"cc"="acc", then ×3 → "accaccacc".

#### 🔁 Variations & Follow-ups
- Recursive parsing is an alternative.

---

### 10. Asteroid Collision
**Difficulty:** Medium · **Asked at:** Amazon, Meta · **LeetCode #:** 735

#### 📋 Problem Statement
Asteroids move right (+) or left (−); equal sizes annihilate, larger survives. Return the final state.

#### 🔍 Pattern Recognition
- "collisions resolved against the most recent survivor" → **simulation with a stack**.

#### ⚡ Optimized Approach
**Complexity:** Time O(n), Space O(n).
```javascript
function solveOptimal(asteroids) {
  const stack = [];
  for (const a of asteroids) {
    let alive = true;
    while (alive && a < 0 && stack.length > 0 && stack.at(-1) > 0) {
      const top = stack.at(-1);
      if (top < -a) stack.pop();          // top destroyed, continue checking
      else if (top === -a) { stack.pop(); alive = false; } // both destroyed
      else alive = false;                  // incoming destroyed
    }
    if (alive) stack.push(a);
  }
  return stack;
}
```

#### 🧪 Walkthrough
`[5,10,-5]` → -5 hits 10 (10 survives) → `[5,10]`. `[8,-8]` → annihilate → `[]`.

#### 🔁 Variations & Follow-ups
- Collisions only happen between a right-mover (on stack) and a left-mover (incoming).

➡️ Next: [03 · Advanced & Extras](./03-advanced-and-extras.md)
