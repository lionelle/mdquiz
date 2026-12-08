---
id: m09-match-dp-approaches-v2
title: Match each approach to its space cost - variation 2
kind: matching
points: 1
tags: [module-09, theory]
pairs:
  - left: "Plain recursion"
    right: "$O(n)$ - only the call stack, since nothing is stored"
  - left: "Memoization (top-down)"
    right: "$O(n)$ cache **plus** $O(n)$ call stack"
  - left: "Tabulation with a full table"
    right: "$O(n)$ table, and no call stack at all"
  - left: "Tabulation keeping only the last two values"
    right: "$O(1)$ - two variables are enough"
distractors: ["$O(n^2)$ - a row is kept for every level of recursion", "$O(\\log n)$ - the table halves at each step"]
feedback:
  general: "Ranking the four by **space** rather than time separates them in a way the $O(n)$ time bound cannot. Plain recursion is the surprising entry: it is catastrophically slow but actually quite frugal with memory, since it stores nothing and only one root-to-leaf path is ever on the stack - $O(n)$. Memoization pays the most: it keeps the cache *and* the stack, so it is $O(n)$ twice over, and the stack is what makes it capable of overflowing on a large $n$. Tabulation with a full table also uses $O(n)$, but with no recursion it cannot overflow. And the two-variable version is the winner outright: since each cell reads only the two before it and nothing looks back further, the array can be discarded entirely for $O(1)$ space. Memoization cannot make that optimization, because a recursive call may ask for **any** cached value at any moment and there is no way to know which entries are finished with. The two unused options describe shapes none of these have - nothing here keeps a row per level, and nothing halves."
---

Match each way of computing Fibonacci to how much memory it uses. Not every option is used.
