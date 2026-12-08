---
id: m09-theory-when-not-dp
title: When dynamic programming does not help
kind: multiple_select
points: 1
tags: [module-09, theory]
choices:
  - text: "If no subproblem is ever needed twice, caching adds memory and gains nothing."
    correct: true
  - text: "Merge sort's subproblems never overlap - each half is sorted once - so DP does not apply."
    correct: true
  - text: "A cache that is never cleared between top-level calls can report wrong operation counts in an experiment."
    correct: true
  - text: "Memoization uses more memory than plain recursion."
    correct: true
  - text: "Any recursive algorithm can be made faster by memoizing it."
feedback:
  general: "DP pays off only when subproblems repeat. Merge sort is the clean counter-example: it splits into two halves that share nothing, so every subproblem is genuinely new and a cache would only consume memory - it is divide and conquer, not dynamic programming. That is why memoizing *any* recursive algorithm does not make it faster: memoization speeds up recursion with overlap, and does nothing but cost memory without it. The experimental note matters for Project 03: if the cache survives from one top-level call to the next, the second call finds its answer already sitting there and reports almost no work, so a sweep over increasing $n$ measures cache hits rather than the algorithm. Clearing the cache between measurements is what keeps the numbers meaningful."
---

Select **every** true statement.
