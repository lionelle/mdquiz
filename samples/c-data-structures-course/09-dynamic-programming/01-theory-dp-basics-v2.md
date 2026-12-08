---
id: m09-theory-dp-basics-v2
title: What makes a problem suit dynamic programming - variation 2
kind: multiple_select
points: 1
tags: [module-09, theory]
choices:
  - text: "Memoization keeps the recursive shape of the code and only adds a cache."
    correct: true
  - text: "Tabulation removes the recursion entirely, replacing it with a loop."
    correct: true
  - text: "Both approaches solve each distinct subproblem exactly once."
    correct: true
  - text: "Dynamic programming reduces the *number of subproblems*; it does not reduce repeated work."
  - text: "A problem with optimal substructure but no overlapping subproblems is a good DP candidate."
feedback:
  general: "The two styles differ in shape rather than in what they achieve. Memoization is the smaller change to your code: keep the recursion exactly as written, add a cache, and check it before recomputing - which is why it is often the easiest fix to retrofit onto an existing recursive solution. Tabulation restructures the problem entirely, filling a table forwards from the base cases with an ordinary loop, so there is no recursion and no call stack to overflow. Both end up solving each distinct subproblem once, which is the whole source of the speedup. Saying DP reduces the *number of subproblems* has it exactly backwards, and the distinction is the heart of the module: the *set* of distinct subproblems is fixed by the recurrence and DP does not change it at all - what DP eliminates is **solving the same one repeatedly**. Plain `fib(30)` has only 31 distinct subproblems and computes them over a million times. And both conditions are needed: optimal substructure without overlap is plain divide and conquer, as in merge sort, where caching costs memory and saves nothing."
---

Select **every** true statement about dynamic programming.
