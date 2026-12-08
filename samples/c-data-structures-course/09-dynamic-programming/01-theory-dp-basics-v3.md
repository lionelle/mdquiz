---
id: m09-theory-dp-basics-v3
title: What makes a problem suit dynamic programming - variation 3
kind: multiple_select
points: 1
tags: [module-09, theory]
choices:
  - text: "Tabulation cannot cause a stack overflow, because it does not recurse."
    correct: true
  - text: "Memoization needs both a cache **and** a call stack, so it uses more space than tabulation."
    correct: true
  - text: "For Fibonacci, tabulation can be reduced to $O(1)$ space by keeping only the last two values."
    correct: true
  - text: "Memoization can be reduced to $O(1)$ space in the same way."
  - text: "Dynamic programming always produces a faster program than plain recursion."
feedback:
  general: "Space is where the two DP styles genuinely differ, and it is the practical reason to prefer one over the other. Tabulation runs as a loop, so there is no call stack at all - it cannot overflow no matter how large $n$ gets, whereas a memoized recursion for `fib(100000)` would still push 100,000 frames and die. Memoization pays twice over: the cache *and* the stack. And tabulation admits an optimization memoization cannot match: since `table[i]` only ever reads the two cells before it, and nothing looks back further, you can throw the table away and keep two variables, giving $O(1)$ space. Memoization cannot do that, because the recursion may ask for **any** cached value at any time - it has no way to know which entries are finished with, so the whole cache has to stay. 'Always faster than plain recursion' is the over-generalization: DP only helps when subproblems overlap. On merge sort or binary search it adds a cache that is never hit, costing memory and a little time for nothing."
---

Select **every** true statement about dynamic programming.
