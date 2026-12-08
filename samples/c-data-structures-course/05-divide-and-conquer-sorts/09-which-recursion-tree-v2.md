---
id: m05-which-recursion-tree-v2
title: Which recursion tree belongs to quick sort's worst case? - variation 2
kind: multiple_choice
points: 1
tags: [module-05, diagram]
choices:
  - file: parts/m05-09-rt-v2-a.md
  - file: parts/m05-09-rt-v2-b.md
  - file: parts/m05-09-rt-v2-c.md
    correct: true
feedback:
  general: "Quick sort's worst case is the pivot landing at an **end** of every piece, which means one side of the partition is empty (or holds a single element) and the other holds essentially everything left. That is the tree drawn with one child of size 1 and one of size $n-1$, over and over, so the tree is a long thin chain rather than a bushy one. Its depth is $n$ rather than $\\log n$, and since each level still does $O(n)$ work partitioning, the total is $O(n^2)$ - which is what $T(n) = T(n-1) + O(n)$ solves to. The other two are different algorithms. The tree that branches in two but shrinks by only one each time, $T(n) = T(n-1) + T(n-2)$ - that is plain recursive Fibonacci, exponential because the branching continues while the size barely falls. The tree that branches only **once** while halving, $T(n) = T(n/2) + O(1)$ - that is binary search, $O(\\log n)$, since the whole tree is a single path. Reading a recursion tree comes down to two questions: how many children, and how much smaller. Both matter, and neither alone determines the cost."
---

Three recursion trees, each showing how a different algorithm breaks a problem of size $n$ into subproblems.

Which one shows **quick sort in its worst case**?
