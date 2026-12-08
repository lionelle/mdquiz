---
id: m09-theory-dp-basics-v4
title: What makes a problem suit dynamic programming - variation 4
kind: multiple_select
points: 1
tags: [module-09, theory]
choices:
  - text: "Tabulation is top-down and memoization is bottom-up."
  - text: "The two conditions for DP are **overlapping subproblems** and **optimal substructure**."
    correct: true
  - text: "Memoization is top-down: recurse as usual, but remember each answer the first time it is computed."
    correct: true
  - text: "Dynamic programming trades memory for time."
    correct: true
  - text: "For Fibonacci, both DP styles compute the same values as the plain recursion, just without repeating any of them."
    correct: true
feedback:
  general: "Dynamic programming applies when a recursive solution keeps re-solving the same subproblems - that is the overlap - and when the optimal answer can be assembled from optimal answers to those subproblems. Plain recursive Fibonacci is the standard illustration: `fib(30)` computes `fib(28)` twice, `fib(27)` three times, and so on, exploding into over a million additions for an answer that needs 29. Both styles fix this by storing results, which is the trade in one line: spend memory to avoid repeated work. Neither changes *what* is computed - the same recurrence, the same values, the same answer - only how many times each value is derived. The false statement has the directions swapped, and it is the one worth fixing firmly in mind: **memoization is top-down**, starting at `fib(n)` and recursing down while caching on the way back up, and **tabulation is bottom-up**, starting at the base cases and filling forwards with no recursion at all. A useful mnemonic is that memoization is the one that still looks like the recursion you started with."
---

Select **every** true statement about dynamic programming.
