---
id: m10-state-graph-to-matrix
title: Which adjacency matrix represents this graph?
kind: multiple_choice
points: 1
tags: [module-10, diagram]
choices:
  - file: parts/m10-09-mat-a.md
    correct: true
  - file: parts/m10-09-mat-b.md
  - file: parts/m10-09-mat-c.md
feedback:
  general: "Read each arrow as: put a 1 at row **from**, column **to**. The five edges are A to B, A to C, B to D, C to B and D to C, so row A has 1s in columns B and C, row B has a 1 in column D, row C has a 1 in column B, and row D has a 1 in column C. Both wrong options come from a specific misreading. The **transpose** matrix - it records each edge backwards, so its row A is empty even though A has two edges leaving it; that is the mistake you make by reading the arrow into the row rather than out of it. The **symmetric** matrix, mirroring every edge, which is what an *undirected* graph would produce - and it is wrong here because, for example, B to D exists while D to B does not. A useful check: in a directed graph the matrix is generally **not** symmetric, so a symmetric matrix should make you suspicious immediately."
---

```dot
digraph g {
  rankdir=LR;
  node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.45];
  A -> B; A -> C; B -> D; C -> B; D -> C;
}
```

This is a **directed** graph. Which adjacency matrix represents it, with rows meaning *from* and columns meaning *to*?
