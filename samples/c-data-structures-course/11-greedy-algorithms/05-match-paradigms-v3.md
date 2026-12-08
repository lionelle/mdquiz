---
id: m11-match-paradigms-v3
title: Match each paradigm to its weakness - variation 3
kind: matching
points: 1
tags: [module-11, theory]
pairs:
  - left: "Greedy"
    right: "May return a suboptimal answer, and needs a proof to rule that out"
  - left: "Dynamic programming"
    right: "Spends memory on a table or cache that may be large"
  - left: "Divide and conquer"
    right: "Gains nothing when the subproblems overlap, since it recomputes them"
  - left: "Exhaustive search"
    right: "Always correct, and usually far too slow to run"
distractors: ["Cannot handle recursive problems at all", "Requires the input to be sorted first"]
feedback:
  general: "Each paradigm buys something and pays for it somewhere, and naming the cost is the fastest way to decide between them. Greedy is cheap in both time and memory, and pays by being *possibly wrong* - which is why its correctness is a theorem rather than an observation. Dynamic programming buys correctness and speed on overlapping subproblems, and pays in memory: a table indexed by two large dimensions can be enormous, and there are problems where it simply will not fit. Divide and conquer pays nothing extra but gains nothing either when subproblems repeat - plain recursive Fibonacci *is* divide and conquer, and it is exponential precisely because it keeps re-solving the same pieces. Exhaustive search is the honest baseline: guaranteed to find the optimum, and typically exponential, which is why it is the thing the other three exist to avoid. The two unused options are not weaknesses any of these have - all four handle recursion perfectly well, and none of them requires sorted input as such."
---

Match each paradigm to its characteristic weakness. Not every description is used.
