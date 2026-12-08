---
id: m05-which-recursion-tree
title: Which recursion tree belongs to merge sort?
kind: multiple_choice
points: 1
tags: [module-05, diagram]
choices:
  - file: parts/m05-09-rt-a.md
    correct: true
  - file: parts/m05-09-rt-b.md
  - file: parts/m05-09-rt-c.md
feedback:
  general: "Read two things off a recursion tree: how many children each node has, and how much smaller they are. Merge sort makes **two** recursive calls, each on **half** the data - $T(n) = 2T(n/2) + O(n)$ - so the tree branches in two and the sizes halve. That is the diagram to pick, and the shape explains the runtime: each level totals $n$ elements, and there are $\\log n$ levels. The tree that branches only **once** per level while still halving, which is $T(n) = T(n/2) + O(1)$ - that is **binary search**, and it is $O(\\log n)$ because the whole tree is a single path. The tree that branches in two but shrinks by only **one** each time, $T(n) = T(n-1) + T(n-2)$ - that is plain recursive Fibonacci, and because the size barely decreases while the branching continues, the tree is exponential. Same picture, three completely different costs, and the difference is entirely in how fast the subproblems shrink."
---

Three recursion trees, each showing how a different algorithm breaks a problem of size $n$ into subproblems.

Which one belongs to **merge sort**?
