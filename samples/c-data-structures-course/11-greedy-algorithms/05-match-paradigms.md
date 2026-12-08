---
id: m11-match-paradigms
title: Match each paradigm to how it works
kind: matching
points: 1
tags: [module-11, theory]
pairs:
  - left: "Greedy"
    right: "Commit to the locally best choice and never reconsider"
  - left: "Divide and conquer"
    right: "Split into independent subproblems, solve each, combine"
  - left: "Dynamic programming"
    right: "Solve overlapping subproblems once and store the results"
distractors: ["Try every possibility and keep the best", "Sort the input first, then binary search it", "Hash the input and look it up in constant time"]
feedback:
  general: "Three ways of attacking a problem, distinguished by what they do with subproblems. Greedy never looks back, which makes it fast and simple but means it is only correct when a proof says so. Divide and conquer splits into subproblems that do **not** overlap - merge sort's two halves share nothing - so there is nothing worth caching. Dynamic programming is for the case where they *do* overlap, spending memory to avoid recomputation. Recognizing which shape a problem has is most of the work: Fibonacci by recursion has heavy overlap and so calls for DP, while merge sort has none and calls for divide and conquer. Of the unused options, trying every possibility is exhaustive search rather than a strategy for structuring a solution, and the other two are specific techniques rather than paradigms."
---

Match each algorithmic paradigm to how it works. Not every description is used.
