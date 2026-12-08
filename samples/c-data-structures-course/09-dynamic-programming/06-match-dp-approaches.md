---
id: m09-match-dp-approaches
title: Match each approach to its behavior
kind: matching
points: 1
tags: [module-09, theory]
pairs:
  - left: "Plain recursion"
    right: "$O(2^n)$ time, $O(n)$ stack, recomputes everything"
  - left: "Memoization (top-down)"
    right: "$O(n)$ time, $O(n)$ cache plus $O(n)$ stack"
  - left: "Tabulation (bottom-up)"
    right: "$O(n)$ time, no recursion and no call stack at all"
distractors: ["$O(\\log n)$ time, because it halves the problem", "$O(1)$ time, because the answer is looked up"]
feedback:
  general: "All three compute the same values from the same recurrence; what differs is how much work they repeat and where they keep things. Plain recursion re-derives every subproblem each time it is needed, giving exponential time, though only one path is ever on the stack so space stays $O(n)$. Memoization keeps the recursive shape but records each answer, so each subproblem is solved once - $O(n)$ time, at the cost of both a cache and a call stack. Tabulation reaches the same $O(n)$ by looping forwards from the base cases with no stack at all, so it cannot overflow on a large $n$ - and because each cell only reads the two before it, the table can collapse to two variables for $O(1)$ space, as Project 03 points out. The two unused options describe algorithms of a different shape: nothing here halves the problem, and nothing has the answer precomputed."
---

Match each way of computing Fibonacci to its cost. Not every option is used.
