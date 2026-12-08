---
id: m10-state-graph-to-matrix-v4
title: Which adjacency matrix represents this graph? - variation 4
kind: multiple_choice
points: 1
tags: [module-10, diagram]
choices:
  - file: parts/m10-09-mat-v4-c.md
  - file: parts/m10-09-mat-v4-b.md
  - file: parts/m10-09-mat-v4-a.md
    correct: true
feedback:
  general: "Read each arrow as: put a 1 at row **from**, column **to**. The five edges are A to B, A to C, B to D, C to D and D to A, so row A has 1s in columns B and C, row B has a 1 in column D, row C has a 1 in column D, and row D has a 1 in column A. Counting is the first check: five edges means exactly **five** 1s in the matrix, which immediately rules out the symmetric option with its ten. Column D having two 1s is the second useful feature - D has in-degree 2, since both B and C point at it - and it shows that reading *down a column* gives you in-degree just as reading *across a row* gives out-degree. The **transpose** swaps those two readings, so in it row D gains two 1s while column D drops to one; that is the mistake you make by recording an arrow into the row rather than out of it. The **symmetric** matrix mirrors every edge, which is what an *undirected* graph would produce, and it is wrong here because B points to D while D does not point back."
---

```dot
digraph g {
  rankdir=LR;
  node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.45];
  A -> B; A -> C; B -> D; C -> D; D -> A;
}
```

This is a **directed** graph. Which adjacency matrix represents it, with rows meaning *from* and columns meaning *to*?
