---
id: m09-ordering-tabulation-v2
title: Order the cells tabulation fills - variation 2
kind: ordering
points: 1
tags: [module-09, theory]
items:
  - "Set the base case table[0] = 1"
  - "Set the base case table[1] = 1"
  - "Add table[1] + table[0] to get table[2]"
  - "Add table[2] + table[1] to get table[3]"
  - "Add table[3] + table[2] to get table[4]"
feedback:
  general: "Tabulation is bottom-up: it starts from the base cases and fills forwards, and the order is forced by the dependencies - `table[4]` cannot be computed before `table[3]` and `table[2]` exist. Note the base cases here are 1 and 1 rather than 0 and 1, which shifts every value but changes nothing about the procedure; the *order* of filling depends only on the recurrence's shape, not on what the starting values are. That is the whole difference from memoization, which starts at the top and recurses **down**, computing the same cells in the opposite direction and only filling them as the recursion unwinds. Both end with every cell computed exactly once, which is why they share the same $O(n)$ time; they differ in direction and in what they cost you. Tabulation needs no call stack, so it cannot overflow on a large $n$ - and because each cell only ever reads the two before it, you can drop the table entirely and keep two variables, giving $O(1)$ space. Memoization cannot do that: it has to keep the whole cache **and** the stack."
---

A bottom-up (tabulation) solution fills a table where `table[i] = table[i-1] + table[i-2]`, starting from base cases of 1 and 1. Put the steps in the order it performs them.
