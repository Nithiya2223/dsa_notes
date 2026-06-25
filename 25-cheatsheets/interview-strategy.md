# 🎯 Interview Strategy

> How to actually *perform* in a coding interview — the meta-skills that turn "I knew the answer" into
> "I got the offer." Patterns get you the algorithm; this gets you the signal.

---

## ⏰ The First 5 Minutes (do not skip)

1. **Repeat the problem in your own words.** "So I'm given… and I need to return… is that right?"
   Confirms understanding and buys thinking time.
2. **Ask clarifying questions** (see the list below). Write down the answers.
3. **State the input/output types and constraints** explicitly. Note the bound on `n` — it leaks the
   expected complexity.
4. **Give 1–2 concrete examples**, including an edge case, and confirm the expected output by hand.
5. **State the brute force + its complexity**, then say why you'll optimize ("n is 10⁵ so O(n²) is too slow").

> Spending 5 focused minutes here prevents 20 minutes of coding the wrong thing.

---

## 🗣️ Thinking Out Loud (this is graded)

Interviewers score **communication and problem-solving**, not just the final code. Narrate:

- **Planning:** "The brute force is O(n²). I notice I keep searching for a complement, which suggests a hashmap → O(n)."
- **While coding:** "I'll keep a map from value to index; for each number I check if its complement is already stored…"
- **Trade-offs:** "This is O(n) time, O(n) space. If space matters and the array is sorted, two pointers gives O(1) space."

A right idea spoken aloud earns credit; a wrong idea spoken aloud invites a corrective hint. **Silence
is the enemy.**

---

## ❓ Clarifying Questions vs Assumptions

**Ask** when the answer changes your approach:
- Input size / value ranges? (drives complexity & overflow)
- Sorted? duplicates? negatives? empty allowed?
- Modify input in place, or return new? (affects space)
- One answer or all answers? count or the items?
- How are ties / invalid inputs handled?

**Assume (and state it)** for trivial details: "I'll assume input is non-null; let me know if not."
Don't burn time asking about things that don't change the solution.

---

## 🧱 How To Handle Being Stuck

1. **Go back to a concrete example** and trace it slowly — the pattern often reveals itself.
2. **Reduce the problem:** solve a smaller/simpler version first.
3. **Name the brute force**, then attack its bottleneck with a leverage point (cache? hashmap? sort? window? heap?).
4. **Think about the data structure that gives the operation you keep needing** (O(1) lookup → hashmap; min/max → heap; ordered → BST/sorted).
5. **Say what you're trying** out loud — the interviewer can nudge you, and they're scoring your process.
6. **Don't freeze silently.** "Let me think about why my current idea is too slow…" keeps you in dialogue.

---

## 🔁 Handling Follow-up Questions

Interviewers extend the problem to probe depth. Anticipate:
- "What if the input is **sorted**?" → maybe two pointers / binary search.
- "What if it's a **stream** (can't store all)?" → heap / running stats / reservoir sampling.
- "What about **duplicates** / **negatives**?" → adjust the technique (e.g., window → prefix+map).
- "Can you do it in **O(1) space**?" → in-place / two pointers / bit tricks.
- "How would you **scale** this?" → talk sharding, external sort, caching (systems-level).

Treat each follow-up as a fresh mini-problem: clarify → adjust the approach → re-state complexity.

---

## 🚩 Red Flags Interviewers Watch For

- **Coding before understanding** — jumping in without examples/constraints.
- **Silence** — long stretches with no narration.
- **Complexity mismatch** — O(n²) when the constraints demand O(n log n) and not noticing.
- **Can't explain *why*** the solution is correct — looks like memorization.
- **Ignoring edge cases** — empty, single element, overflow, duplicates.
- **Not testing** — declaring "done" without tracing an example.
- **Defensiveness about hints** — take nudges gracefully; collaboration is a positive signal.
- **Messy code** — unclear names, no structure; readability counts.

---

## ✅ The Closing Few Minutes

- **Test by hand:** trace the normal case, then **edge cases** (empty, single, all-same, max size). Fix bugs you find — catching your own is a big plus.
- **State final complexity** (time and space) and any assumptions.
- **Mention improvements** you didn't have time for ("with a heap this becomes O(n log k)").

---

## 📊 How FAANG Evaluates Coding Interviews (the rubric)

Most big-tech rubrics score roughly these dimensions:

| Dimension | What "strong" looks like |
|-----------|--------------------------|
| **Problem solving** | Finds an efficient approach, reasons about trade-offs, handles follow-ups |
| **Coding** | Clean, correct, idiomatic; good names; compiles in their head |
| **Communication** | Narrates clearly, asks the right questions, collaborates on hints |
| **Verification / testing** | Proactively tests, finds and fixes bugs, covers edge cases |
| **Complexity analysis** | States and justifies time/space; recognizes optimality |

> You don't need the perfect optimal solution every time. A **clearly-communicated, working solution
> with correct complexity analysis and tested edge cases** beats a silent, buggy "optimal" attempt.

---

## 🧭 One-Page Game Plan

```
1. Restate + clarify (input, output, constraints, edge cases)
2. Examples by hand (normal + edge)
3. Brute force + complexity → "too slow because…"
4. Identify the pattern (use the Pattern Recognition Guide) + leverage point
5. State the optimal approach + complexity BEFORE coding
6. Code cleanly, narrating as you go
7. Trace an example + edge cases; fix bugs
8. State final complexity + possible improvements
```

> Practice this loop until it's automatic. Under stress you fall back to your process — make the
> process good.

Related: [Pattern Recognition Guide](./pattern-recognition-guide.md) · [Complexity Cheatsheet](./complexity-cheatsheet.md) · [JS DSA Tricks](./javascript-dsa-tricks.md) · [How To Think About Problems](../01-foundations/07-how-to-think-about-problems.md)
