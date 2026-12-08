---
id: m09-theory-dp-basics
title: What makes a problem suit dynamic programming
kind: multiple_select
points: 1
tags: [module-09, theory]
choices:
  - text: "The problem has **overlapping subproblems** - the same subproblem is solved more than once."
    correct: true
  - text: "The problem has **optimal substructure** - an optimal solution is built from optimal solutions to subproblems."
    correct: true
  - text: "Dynamic programming trades memory for time by storing results instead of recomputing them."
    correct: true
  - text: "Memoization is top-down: recurse, but remember each answer the first time it is computed."
    correct: true
  - text: "Tabulation is top-down and memoization is bottom-up."
feedback:
  general: "Dynamic programming applies when a recursive solution keeps re-solving the same subproblems - that is the overlap - and when the optimal answer can be assembled from optimal answers to those subproblems. Plain recursive Fibonacci is the standard illustration: `fib(30)` computes `fib(28)` twice, `fib(27)` three times, and so on, exploding into millions of calls for an answer that needs 29 additions. Both DP styles fix this by storing results, spending memory to avoid repeated work. Calling tabulation top-down and memoization bottom-up has the directions swapped: **memoization is top-down** - recurse as normal, but cache each result the first time it is computed - and **tabulation is bottom-up**, filling a table from the base cases upward with no recursion at all. Both solve each subproblem exactly once; they differ only in which end they start from."
---

Dynamic programming is worth applying to a problem under certain conditions. Select **every** true statement about when it applies and how it works.
