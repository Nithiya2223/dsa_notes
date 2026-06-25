# 🚀 DSA Course — Pattern-First Prep for FAANG Interviews

A complete, self-contained Data Structures & Algorithms course built for one purpose:
**getting you from "I know basic DSA but freeze on new problems" to "I recognize the
pattern in 60 seconds and know exactly which technique to apply."**

All code is in **JavaScript**. Every concept is grounded in *how computers actually work*
so you understand the *why*, not just memorize the *what*.

---

## 🎯 Who This Is For

- You know the basics (loops, arrays, functions, basic recursion).
- You struggle to **recognize which pattern/technique a problem needs**.
- You want to crack **FAANG / top product company** coding interviews.
- You learn best from **brute force → optimized** progressions with full explanations.

If you've solved a few LeetCode problems but feel like every new problem is "from scratch,"
this course is built for you. The entire focus is **pattern recognition**.

---

## 🧱 How This Course Is Structured

Every topic folder (except foundations & cheatsheets) follows a **3-file system**:

| File | Purpose |
|------|---------|
| `01-concepts-and-patterns.md` | **The theory.** What the structure/technique is, how it works in memory, every sub-pattern, and a **pattern-recognition flowchart** so you can spot it in the wild. |
| `02-interview-questions.md` | **The practice.** Real FAANG questions, each with **brute force → optimized** solutions in JS, complexity reasoning, and a step-by-step trace. |
| `03-advanced-and-extras.md` | **The edge.** Hard-problem patterns, edge cases, hybrid problems, company-specific tendencies, and a template to memorize. |

> Read `01` first to learn the pattern. Drill `02` to build recognition. Skim `03` before interviews.

---

## 📚 Full Table of Contents

### 🧭 Getting Started
- [00 — How To Use This Course (16-week study plan)](./00-how-to-use/study-plan.md)

### 🏛️ Foundations (read these first)
- [01 — Foundations](./01-foundations/)
  - [01 · How Memory Works](./01-foundations/01-how-memory-works.md)
  - [02 · Time Complexity](./01-foundations/02-time-complexity.md)
  - [03 · Space Complexity](./01-foundations/03-space-complexity.md)
  - [04 · Big-O Cheatsheet](./01-foundations/04-big-o-cheatsheet.md)
  - [05 · Recursion & the Call Stack](./01-foundations/05-recursion-and-call-stack.md)
  - [06 · Iteration vs Recursion](./01-foundations/06-iteration-vs-recursion.md)
  - [07 · How To Think About Problems](./01-foundations/07-how-to-think-about-problems.md) ⭐

### 🧮 Core Data Structures & Techniques
- [02 — Arrays](./02-arrays/)
- [03 — Strings](./03-strings/)
- [04 — HashMaps & Sets](./04-hashmaps-and-sets/)
- [05 — Two Pointers](./05-two-pointers/)
- [06 — Sliding Window](./06-sliding-window/)
- [07 — Prefix Sum](./07-prefix-sum/)
- [08 — Linked Lists](./08-linked-lists/)
- [09 — Stacks](./09-stacks/)
- [10 — Queues](./10-queues/)

### 🔁 Algorithmic Techniques
- [11 — Recursion & Backtracking](./11-recursion-and-backtracking/)
- [12 — Binary Search](./12-binary-search/)
- [13 — Sorting](./13-sorting/)

### 🌳 Trees & Hierarchical Structures
- [14 — Trees](./14-trees/)
- [15 — Binary Search Trees](./15-binary-search-trees/)
- [16 — Heaps & Priority Queues](./16-heaps-and-priority-queues/)
- [17 — Tries](./17-tries/)

### 🕸️ Graphs & Advanced
- [18 — Graphs](./18-graphs/)
- [19 — Dynamic Programming](./19-dynamic-programming/)
- [20 — Greedy](./20-greedy/)
- [21 — Bit Manipulation](./21-bit-manipulation/)
- [22 — Math & Number Theory](./22-math-and-number-theory/)
- [23 — Interval Problems](./23-interval-problems/)
- [24 — Monotonic Stack & Queue](./24-monotonic-stack-and-queue/)

### 📋 Cheatsheets (bookmark these)
- [25 — Cheatsheets](./25-cheatsheets/)
  - [Pattern Recognition Guide](./25-cheatsheets/pattern-recognition-guide.md) ⭐ *most-used file*
  - [Complexity Cheatsheet](./25-cheatsheets/complexity-cheatsheet.md)
  - [JavaScript DSA Tricks](./25-cheatsheets/javascript-dsa-tricks.md)
  - [Interview Strategy](./25-cheatsheets/interview-strategy.md)

---

## 🗓️ 16-Week Study Plan (overview)

| Week | Focus |
|------|-------|
| 1 | Foundations (all 7 files) |
| 2 | Arrays + Strings |
| 3 | HashMaps + Sets + Two Pointers |
| 4 | Sliding Window + Prefix Sum |
| 5 | Linked Lists + Stacks |
| 6 | Queues + Recursion fundamentals |
| 7 | Backtracking |
| 8 | Binary Search + Sorting |
| 9 | Trees (BFS + DFS) |
| 10 | BSTs + Heaps |
| 11 | Tries + Graphs part 1 |
| 12 | Graphs part 2 (Topo sort, Union Find, Dijkstra) |
| 13 | Dynamic Programming part 1 (1D DP) |
| 14 | Dynamic Programming part 2 (2D DP, intervals) |
| 15 | Greedy + Bit Manipulation + Math |
| 16 | Monotonic Stack + Intervals + Mock interviews |

👉 **[Full week-by-week plan with specific LeetCode problems](./00-how-to-use/study-plan.md)**

---

## 💻 How To Use LeetCode Alongside This Repo

1. **Read the `01-concepts-and-patterns.md`** for the topic. Understand the memory model and the pattern recognition triggers.
2. **Solve 1–2 problems from `02-interview-questions.md` yourself first** (give it 20–25 min) before reading the solution.
3. **Open the matching LeetCode problem**, submit your solution, and compare with the optimized version here.
4. **Tag every problem you do on LeetCode by pattern** (e.g. "sliding-window", "two-pointers"). After ~150 problems, you'll feel the patterns click.
5. **Before interviews**, re-read each `03-advanced-and-extras.md` and the [pattern recognition guide](./25-cheatsheets/pattern-recognition-guide.md).

---

## 🧭 Recommended Order (for someone weak on patterns)

> Don't jump around. Patterns build on each other.

1. **Foundations** — you cannot reason about optimization without complexity intuition.
2. **Arrays → Strings → HashMaps** — the bread and butter; most problems reduce to these.
3. **Two Pointers → Sliding Window → Prefix Sum** — the three "scan an array smartly" patterns. Learn to distinguish them.
4. **Linked Lists → Stacks → Queues** — pointer manipulation and LIFO/FIFO thinking.
5. **Recursion & Backtracking → Binary Search → Sorting** — core techniques.
6. **Trees → BSTs → Heaps → Tries** — hierarchical structures.
7. **Graphs → DP → Greedy** — the "hard" tier where interviews are won.
8. **Bit Manipulation → Math → Intervals → Monotonic Stack** — high-leverage specialty patterns.

---

## ✅ A Promise

By the end, when you read *"find the longest substring without repeating characters,"*
you won't think *"uh… nested loops?"* — you'll think
*"variable-size sliding window with a hashmap of last-seen indices,"* and you'll write the
template from muscle memory.

That's the goal. Let's go. → [Start with the study plan](./00-how-to-use/study-plan.md)
