---
id: m09-ordering-tabulation
title: Order the cells tabulation fills
kind: ordering
points: 1
tags: [module-09, theory]
items:
  - "Set the base case table[0] = 0"
  - "Set the base case table[1] = 1"
  - "Add table[1] + table[0] to get table[2]"
  - "Add table[2] + table[1] to get table[3]"
  - "Add table[3] + table[2] to get table[4]"
  - "Add table[4] + table[3] to get table[5]"
feedback:
  general: "Tabulation is bottom-up: it starts from the base cases and fills forwards, and the order is forced by the dependencies - `table[4]` cannot be computed before `table[3]` and `table[2]` exist. That is the whole difference from memoization, which starts at `fib(5)` and recurses *down*, computing the same cells in the opposite direction and only filling them as the recursion unwinds. Both end up with every cell computed exactly once, which is why they share the same $O(n)$ time; they differ in direction and in what they cost you. Tabulation needs no call stack, so it cannot overflow on a large $n$ - and because each cell only ever reads the two before it, you can drop the table entirely and keep two variables, giving $O(1)$ space. Memoization cannot do that: it has to keep the whole cache *and* the stack."
---

A bottom-up (tabulation) solution computes `fib(5)`. Put the cells in the order it fills them.
