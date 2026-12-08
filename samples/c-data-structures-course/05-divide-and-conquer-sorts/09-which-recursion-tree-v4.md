---
id: m05-which-recursion-tree-v4
title: Which recursion tree belongs to plain recursive Fibonacci? - variation 4
kind: multiple_choice
points: 1
tags: [module-05, diagram]
choices:
  - file: parts/m05-09-rt-v2-c.md
  - file: parts/m05-09-rt-v2-a.md
    correct: true
  - file: parts/m05-09-rt-v2-b.md
feedback:
  general: "Plain recursive Fibonacci calls itself **twice**, on $n-1$ and $n-2$ - $T(n) = T(n-1) + T(n-2)$ - and the tree whose children are $n-1$ and $n-2$ draws exactly that. It is the worst of the three by a wide margin, and the reason is the combination: it branches fully, like merge sort, but the subproblems shrink by a mere **one** each time instead of halving. So the tree is both bushy *and* deep, roughly $n$ levels with the node count doubling on the way down, which is where the exponential cost comes from. That is why `fib(50)` is unreachable by this method while an $O(n^2)$ algorithm handles $n = 50{,}000$ comfortably, and it is the problem Module 09 solves by noticing that the same subproblems appear over and over. The other two: the chain of $1$ and $n-1$ children is quick sort's worst case, $O(n^2)$ - it branches, but one side is always trivial. The plain chain of halvings is binary search, $O(\\log n)$. Three trees, three costs spanning logarithmic to exponential, and the difference is entirely in how many children each node has and how fast the subproblems shrink."
---

Three recursion trees, each showing how a different algorithm breaks a problem of size $n$ into subproblems.

Which one belongs to **plain recursive Fibonacci**?
