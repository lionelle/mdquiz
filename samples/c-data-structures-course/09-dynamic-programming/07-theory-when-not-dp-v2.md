---
id: m09-theory-when-not-dp-v2
title: When dynamic programming does not help - variation 2
kind: multiple_select
points: 1
tags: [module-09, theory]
choices:
  - text: "Binary search has no overlapping subproblems, so memoizing it would gain nothing."
    correct: true
  - text: "A cache only pays for itself when the same key is requested more than once."
    correct: true
  - text: "Adding a cache to an algorithm with no overlap makes it slower, not just larger."
    correct: true
  - text: "Any recursive algorithm can be made faster by memoizing it."
  - text: "Overlap alone is enough; optimal substructure is optional."
feedback:
  general: "A cache is a bet that you will be asked the same question twice, and when that bet loses you pay for it twice over - the memory to hold entries that are never read, and the time spent checking and populating the cache on every single call. That last cost is the point worth being precise about: memoizing an algorithm with no overlap is a genuine slowdown, not a harmless precaution. Binary search is a clean example, since each recursive call works on a range the previous calls never touched; the same is true of merge sort, whose two halves share nothing. Both are **divide and conquer**, which splits into *independent* subproblems, as opposed to dynamic programming, which is for subproblems that keep reappearing. Treating optimal substructure as optional drops a real requirement. Both conditions are needed: without **optimal substructure** - the guarantee that an optimal whole is built from optimal parts - caching subproblem answers can be actively wrong, because the best answer to a subproblem might not be the one that belongs in the best overall solution."
---

Select **every** true statement.
