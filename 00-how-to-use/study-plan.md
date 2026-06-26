# 🗓️ 16-Week FAANG Prep Study Plan

This plan assumes **~10–15 hours/week** (1.5–2 hrs/day). Adjust pace to your schedule, but
**do not skip Foundations** — every optimization argument later depends on complexity intuition.

**How to use each week:**
1. Read the listed files from this repo.
2. Solve the listed LeetCode problems (attempt yourself for 20–25 min before looking at hints).
3. Hit the daily time estimate.
4. Use the **"You're ready to move on when…"** self-check honestly.
5. Solve the **mini-challenge** with *no hints* to confirm mastery.

> 💡 Track every problem you solve in a spreadsheet with columns: `Problem | Pattern | Solved unaided? | Date | Notes`. Patterns become obvious once you have ~50 rows tagged.

---

## Week 1 — Foundations

**Read:** All of `01-foundations/` (files 01–07).

**LeetCode (warm-up, easy):**
- 1480. Running Sum of 1d Array
- 1672. Richest Customer Wealth
- 412. Fizz Buzz
- 509. Fibonacci Number (do it recursively, then with memoization, then iteratively)

**Daily time:** ~1.5 hrs reading + 30 min coding.

**You're ready to move on when you can:**
- Explain why array access is O(1) but search is O(n).
- Look at `n ≤ 10^5` and say "I need O(n) or O(n log n)."
- Draw the call stack for a recursive Fibonacci.
- Convert a simple recursion to iteration.

**Mini-challenge (no hints):** Write `factorial(n)` recursively *and* iteratively, then explain the space complexity difference.

---

## Week 2 — Arrays + Strings

**Read:** `02-arrays/` (all 3), `03-strings/` (all 3).

**LeetCode:**
- 1. Two Sum
- 121. Best Time to Buy and Sell Stock
- 217. Contains Duplicate
- 238. Product of Array Except Self
- 53. Maximum Subarray
- 152. Maximum Product Subarray
- 283. Move Zeroes
- 242. Valid Anagram
- 125. Valid Palindrome
- 14. Longest Common Prefix
- 13. Roman to Integer

**Daily time:** ~2 hrs.

**You're ready when you can:** spot Kadane's pattern, use a hashmap for "have I seen this," and do in-place array manipulation without an extra array.

**Mini-challenge:** Solve *Product of Array Except Self* in O(n) time and O(1) extra space (output array doesn't count).

---

## Week 3 — HashMaps + Sets + Two Pointers

**Read:** `04-hashmaps-and-sets/` (all 3), `05-two-pointers/` (all 3).

**LeetCode:**
- 49. Group Anagrams
- 347. Top K Frequent Elements
- 128. Longest Consecutive Sequence
- 36. Valid Sudoku
- 167. Two Sum II (sorted)
- 15. 3Sum
- 11. Container With Most Water
- 26. Remove Duplicates from Sorted Array
- 75. Sort Colors

**Daily time:** ~2 hrs.

**You're ready when you can:** decide between Map and Object, and explain *why* sorting enables the two-pointer approach in 3Sum.

**Mini-challenge:** Solve *3Sum* with no duplicate triplets in O(n²).

---

## Week 4 — Sliding Window + Prefix Sum

**Read:** `06-sliding-window/` (all 3), `07-prefix-sum/` (all 3).

**LeetCode:**
- 3. Longest Substring Without Repeating Characters
- 424. Longest Repeating Character Replacement
- 567. Permutation in String
- 76. Minimum Window Substring
- 209. Minimum Size Subarray Sum
- 560. Subarray Sum Equals K
- 303. Range Sum Query — Immutable
- 523. Continuous Subarray Sum

**Daily time:** ~2.5 hrs (windows are tricky).

**You're ready when you can:** instantly tell fixed-size vs variable-size window, and know when prefix-sum + hashmap beats a window.

**Mini-challenge:** Solve *Minimum Window Substring* in O(n).

---

## Week 5 — Linked Lists + Stacks

**Read:** `08-linked-lists/` (all 3), `09-stacks/` (all 3).

**LeetCode:**
- 206. Reverse Linked List
- 21. Merge Two Sorted Lists
- 143. Reorder List
- 19. Remove Nth Node From End of List
- 141. Linked List Cycle
- 20. Valid Parentheses
- 155. Min Stack
- 150. Evaluate Reverse Polish Notation
- 739. Daily Temperatures

**Daily time:** ~2 hrs.

**You're ready when you can:** reverse a list in-place without thinking, use fast/slow pointers, and recognize "matching/nesting → stack."

**Mini-challenge:** Detect a cycle *and* return the node where it begins (Floyd's), no extra memory.

---

## Week 6 — Queues + Recursion Fundamentals

**Read:** `10-queues/` (all 3), `01-foundations/05-recursion-and-call-stack.md` (re-read), `11-recursion-and-backtracking/01-concepts-and-patterns.md`.

**LeetCode:**
- 232. Implement Queue using Stacks
- 622. Design Circular Queue
- 933. Number of Recent Calls
- 70. Climbing Stairs (recursive + memoized)
- 509. Fibonacci Number
- 206. Reverse Linked List (recursively this time)

**Daily time:** ~2 hrs.

**You're ready when you can:** identify base case + recursive case for any simple recursion, and explain amortized O(1) for queue-via-two-stacks.

**Mini-challenge:** Implement a queue using two stacks with amortized O(1) operations.

---

## Week 7 — Backtracking

**Read:** `11-recursion-and-backtracking/` (all 3).

**LeetCode:**
- 78. Subsets
- 90. Subsets II
- 46. Permutations
- 47. Permutations II
- 39. Combination Sum
- 40. Combination Sum II
- 79. Word Search
- 131. Palindrome Partitioning
- 17. Letter Combinations of a Phone Number
- 51. N-Queens

**Daily time:** ~2.5 hrs.

**You're ready when you can:** write the choose → explore → un-choose template from memory and handle duplicate-skipping.

**Mini-challenge:** Solve *Subsets II* (with duplicates) producing no duplicate subsets.

---

## Week 8 — Binary Search + Sorting

**Read:** `12-binary-search/` (all 3), `13-sorting/` (all 3).

**LeetCode:**
- 704. Binary Search
- 74. Search a 2D Matrix
- 875. Koko Eating Bananas
- 153. Find Minimum in Rotated Sorted Array
- 33. Search in Rotated Sorted Array
- 981. Time Based Key-Value Store
- 4. Median of Two Sorted Arrays
- 56. Merge Intervals
- 57. Insert Interval

**Daily time:** ~2.5 hrs.

**You're ready when you can:** recognize "binary search on the answer" (Koko), and write a bug-free binary search with correct boundary handling.

**Mini-challenge:** Solve *Koko Eating Bananas* (binary search on answer space).

---

## Week 9 — Trees (BFS + DFS)

**Read:** `14-trees/` (all 3).

**LeetCode:**
- 226. Invert Binary Tree
- 104. Maximum Depth of Binary Tree
- 543. Diameter of Binary Tree
- 110. Balanced Binary Tree
- 100. Same Tree
- 572. Subtree of Another Tree
- 102. Binary Tree Level Order Traversal
- 199. Binary Tree Right Side View
- 1448. Count Good Nodes in Binary Tree
- 124. Binary Tree Maximum Path Sum

**Daily time:** ~2.5 hrs.

**You're ready when you can:** write DFS (pre/in/post) and BFS templates cold, and reason with "what does each recursive call return?"

**Mini-challenge:** Compute the diameter of a binary tree in a single DFS pass.

---

## Week 10 — BSTs + Heaps

**Read:** `15-binary-search-trees/` (all 3), `16-heaps-and-priority-queues/` (all 3).

**LeetCode:**
- 700. Search in a BST
- 701. Insert into a BST
- 450. Delete Node in a BST
- 98. Validate Binary Search Tree
- 230. Kth Smallest Element in a BST
- 215. Kth Largest Element in an Array
- 973. K Closest Points to Origin
- 295. Find Median from Data Stream
- 621. Task Scheduler

**Daily time:** ~2.5 hrs.

**You're ready when you can:** use BST in-order = sorted, and pick min-heap vs max-heap for "top K" problems.

**Mini-challenge:** Build a `MedianFinder` using two heaps.

---

## Week 11 — Tries + Graphs Part 1

**Read:** `17-tries/` (all 3), `18-graphs/01-concepts-and-patterns.md` + `02-interview-questions.md` (BFS/DFS problems).

**LeetCode:**
- 208. Implement Trie (Prefix Tree)
- 211. Design Add and Search Words Data Structure
- 212. Word Search II
- 200. Number of Islands
- 133. Clone Graph
- 695. Max Area of Island
- 994. Rotting Oranges
- 417. Pacific Atlantic Water Flow

**Daily time:** ~3 hrs.

**You're ready when you can:** model a grid as a graph, write graph BFS/DFS with a visited set, and build a trie node.

**Mini-challenge:** Solve *Number of Islands* with both DFS and BFS.

---

## Week 12 — Graphs Part 2 (Topo Sort, Union Find, Dijkstra)

**Read:** `18-graphs/03-advanced-and-extras.md` + re-read concepts for topo sort / union find.

**LeetCode:**
- 207. Course Schedule
- 210. Course Schedule II
- 684. Redundant Connection
- 323. Number of Connected Components in an Undirected Graph
- 261. Graph Valid Tree
- 127. Word Ladder
- 269. Alien Dictionary
- 743. Network Delay Time (Dijkstra)

**Daily time:** ~3 hrs.

**You're ready when you can:** detect cycles in a directed graph, run Kahn's topological sort, and use Union-Find for connectivity.

**Mini-challenge:** Solve *Course Schedule II* returning a valid order (topological sort).

---

## Week 13 — Dynamic Programming Part 1 (1D DP)

**Read:** `19-dynamic-programming/01-concepts-and-patterns.md` + easy/medium problems in `02`.

**LeetCode:**
- 70. Climbing Stairs
- 746. Min Cost Climbing Stairs
- 198. House Robber
- 213. House Robber II
- 5. Longest Palindromic Substring
- 647. Palindromic Substrings
- 91. Decode Ways
- 322. Coin Change
- 300. Longest Increasing Subsequence
- 139. Word Break

**Daily time:** ~3 hrs (DP is the make-or-break topic).

**You're ready when you can:** define a state, write the recurrence, code top-down memo, then convert to bottom-up.

**Mini-challenge:** Solve *Coin Change* bottom-up and explain the recurrence out loud.

---

## Week 14 — Dynamic Programming Part 2 (2D DP, intervals)

**Read:** `19-dynamic-programming/03-advanced-and-extras.md` + remaining hard problems in `02`.

**LeetCode:**
- 416. Partition Equal Subset Sum
- 494. Target Sum
- 1143. Longest Common Subsequence
- 72. Edit Distance
- 97. Interleaving String
- 115. Distinct Subsequences
- 312. Burst Balloons
- 10. Regular Expression Matching
- 309. Best Time to Buy and Sell Stock with Cooldown

**Daily time:** ~3.5 hrs.

**You're ready when you can:** set up a 2D DP grid, define the meaning of `dp[i][j]`, and handle interval DP (Burst Balloons).

**Mini-challenge:** Solve *Edit Distance* with a 2D table and explain each transition.

---

## Week 15 — Greedy + Bit Manipulation + Math

**Read:** `20-greedy/` (all 3), `21-bit-manipulation/` (all 3), `22-math-and-number-theory/` (all 3).

**LeetCode:**
- 55. Jump Game
- 45. Jump Game II
- 134. Gas Station
- 763. Partition Labels
- 846. Hand of Straights
- 136. Single Number
- 191. Number of 1 Bits
- 338. Counting Bits
- 268. Missing Number
- 50. Pow(x, n)
- 9. Palindrome Number
- 172. Factorial Trailing Zeroes

**Daily time:** ~3 hrs.

**You're ready when you can:** justify why a greedy choice is safe, and use XOR / bit masks fluently.

**Mini-challenge:** Solve *Single Number* in O(n) time, O(1) space using XOR.

---

## Week 16 — Monotonic Stack + Intervals + Mock Interviews

**Read:** `23-interval-problems/` (all 3), `24-monotonic-stack-and-queue/` (all 3), all of `25-cheatsheets/`.

**LeetCode:**
- 739. Daily Temperatures
- 496. Next Greater Element I
- 503. Next Greater Element II
- 84. Largest Rectangle in Histogram
- 42. Trapping Rain Water (stack approach)
- 252. Meeting Rooms
- 253. Meeting Rooms II
- 435. Non-overlapping Intervals
- 1851. Minimum Interval to Include Each Query

**Plus:** Do **3–5 timed mock interviews** (45 min each) on random problems. Talk out loud. Record yourself.

**Daily time:** ~3.5 hrs.

**You're ready for interviews when you can:** read any of the cheatsheet "signals" and name the technique in under a minute, and finish a medium problem in 25–30 minutes with clear narration.

**Mini-challenge:** Solve *Largest Rectangle in Histogram* with a monotonic stack in O(n).

---

## 🔁 After Week 16 — Maintenance Mode

- Do **2–3 problems/day** mixing patterns (use LeetCode's random or a "blind 75 / NeetCode 150" list).
- Re-do any mini-challenge you couldn't finish unaided.
- Re-read `25-cheatsheets/pattern-recognition-guide.md` weekly until the routing is automatic.
- Schedule mocks with peers — explaining > grinding.

Good luck. The pattern recognition compounds — week 12 you'll be solving things that felt impossible in week 4.
