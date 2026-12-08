---
id: m05-which-recursion-tree-v3
title: Which recursion tree belongs to binary search? - variation 3
kind: multiple_choice
points: 1
tags: [module-05, diagram]
choices:
  - file: parts/m05-09-rt-v2-b.md
    correct: true
  - file: parts/m05-09-rt-v2-c.md
  - file: parts/m05-09-rt-v2-a.md
feedback:
  general: "Binary search looks at the middle element, discards half the range, and searches the other half - **one** recursive call on a problem half the size, which is $T(n) = T(n/2) + O(1)$. That is the tree drawn as a single chain with no branching at all, each node half its parent. Because there is only ever one child, the total work is just the length of the chain, $\\log_2 n$, which is why binary search stays fast on enormous inputs - a million elements takes about 20 steps. The other two branch, and that is the whole difference. The chain of $1$ and $n-1$ children is quick sort's worst case, $O(n^2)$: it branches in two, but one side is always trivial and the other barely shrinks. The tree branching into $n-1$ and $n-2$ is plain recursive Fibonacci, exponential, because it branches fully while the subproblems shrink by only one. Notice that binary search and merge sort both halve, yet one is $O(\\log n)$ and the other $O(n \\log n)$ - halving alone does not determine the cost, and the number of children is what separates them."
---

Three recursion trees, each showing how a different algorithm breaks a problem of size $n$ into subproblems.

Which one belongs to **binary search**?
