---
id: m11-match-paradigms-v4
title: Match each paradigm to what it does with a subproblem - variation 4
kind: matching
points: 1
tags: [module-11, theory]
pairs:
  - left: "Greedy"
    right: "Solves one subproblem per step and discards the alternatives unexamined"
  - left: "Divide and conquer"
    right: "Solves each subproblem once, because none of them recurs"
  - left: "Dynamic programming"
    right: "Solves each distinct subproblem once and keeps the answer for reuse"
  - left: "Plain recursion on an overlapping problem"
    right: "Solves the same subproblem many times over, keeping nothing"
distractors: ["Solves every subproblem in parallel and merges the results", "Avoids subproblems entirely by transforming the input"]
feedback:
  general: "Lining the four up by what happens to a subproblem makes the whole family visible at once. Greedy is the most aggressive: at each step it picks one branch and never even evaluates the others, which is why it is fast and why it can be wrong. Divide and conquer solves every subproblem exactly once, but only because they are independent - there is nothing to reuse, so no cache is needed. Dynamic programming also solves each distinct subproblem once, but has to *work* for it by storing results, because without the store the same subproblem would come round again. And plain recursion on an overlapping problem is the pathological baseline this module started from: it re-derives the same values indefinitely and remembers nothing, which is what turns 29 additions into 1,346,268. Note that DP and divide and conquer land on the same 'once each' outcome by completely different routes, and that is the distinction worth being able to state - identical results, different reasons, and the reason decides whether adding a cache helps or merely costs."
---

Match each approach to what it does with a given subproblem. Not every description is used.
