---
id: m09-ordering-tabulation-v4
title: Order the cells tabulation fills - variation 4
kind: ordering
points: 1
tags: [module-09, theory]
items:
  - "Set table[0] = 0"
  - "Set table[1] = 1"
  - "Compute table[2] = 1"
  - "Compute table[3] = 2"
  - "Compute table[4] = 3"
  - "Compute table[5] = 5"
  - "Return table[5] as the answer"
feedback:
  general: "Tabulation fills forwards from the base cases and the order is forced by the dependencies: each cell reads the two before it, so `table[4]` cannot exist before `table[3]` and `table[2]` do. The values here are the standard Fibonacci sequence from base cases 0 and 1, so `table[5]` is 5, and the final step is simply reading out the cell you were asked for - which is worth listing separately because it is the only step that is not a computation. Contrast the shape with memoization, which starts at `fib(5)` and recurses **down** before filling anything, so its cells are written in the reverse of this order as the stack unwinds. Both compute every cell exactly once and both are $O(n)$; the difference is direction and cost. Tabulation has no call stack to overflow, and since each cell reads only the two before it, the array can be discarded in favor of two variables for $O(1)$ space - an optimization memoization cannot make, because a recursive call might ask for any cached value at any time."
---

A bottom-up (tabulation) solution computes `fib(5)`. Put the steps in the order it performs them.
