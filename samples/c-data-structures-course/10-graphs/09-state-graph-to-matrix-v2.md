---
id: m10-state-graph-to-matrix-v2
title: Which adjacency matrix represents this graph? - variation 2
kind: multiple_choice
points: 1
tags: [module-10, diagram]
choices:
  - file: parts/m10-09-mat-v2-a.md
    correct: true
  - file: parts/m10-09-mat-v2-b.md
  - file: parts/m10-09-mat-v2-c.md
feedback:
  general: "Read each arrow as: put a 1 at row **from**, column **to**. The four edges are A to B, A to D, B to C and C to A, so row A has 1s in columns B and D, row B has a 1 in column C, row C has a 1 in column A, and row D is entirely **empty** - D has an edge arriving but none leaving. That empty row is the quickest way to check your answer, and it is the feature the two wrong matrices get wrong in opposite directions. The **transpose** records every edge backwards, so in it row D has a 1 (from the A-to-D edge read the wrong way) while row A loses one - that is the mistake you make by reading an arrow into the row rather than out of it. The **symmetric** matrix mirrors every edge, which is what an *undirected* graph would produce; it is wrong here because, for example, A points to D but D does not point back. A useful habit: in a directed graph the matrix is generally **not** symmetric, so a symmetric one should make you suspicious immediately, and a vertex with no outgoing edges must show an all-zero row."
---

```dot
digraph g {
  rankdir=LR;
  node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.45];
  A -> B; B -> C; C -> A; A -> D;
}
```

This is a **directed** graph. Which adjacency matrix represents it, with rows meaning *from* and columns meaning *to*?
