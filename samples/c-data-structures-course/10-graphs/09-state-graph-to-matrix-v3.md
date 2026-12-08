---
id: m10-state-graph-to-matrix-v3
title: Which adjacency matrix represents this graph? - variation 3
kind: multiple_choice
points: 1
tags: [module-10, diagram]
choices:
  - file: parts/m10-09-mat-v3-b.md
  - file: parts/m10-09-mat-v3-a.md
    correct: true
  - file: parts/m10-09-mat-v3-c.md
feedback:
  general: "Read each arrow as: put a 1 at row **from**, column **to**. The four edges are A to C, B to A, C to D and D to B, so every row has exactly one 1 - row A in column C, row B in column A, row C in column D, row D in column B. This graph is a directed **cycle** (A to C to D to B and back to A), which gives it a distinctive matrix: exactly one 1 per row *and* exactly one per column, and nothing on the diagonal. Checking both counts is a fast way to confirm your answer. The **transpose** is the trap here and it is a subtle one, because reversing a cycle produces another cycle - it also has one 1 per row and per column, so counting alone will not distinguish it. You have to check an individual edge: A points to C, so `m[A][C]` must be 1 and `m[C][A]` must be 0, and the transpose has that the wrong way round. The **symmetric** matrix mirrors every edge, giving two 1s per row, which an *undirected* graph would produce and this directed one does not."
---

```dot
digraph g {
  rankdir=LR;
  node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.45];
  A -> C; B -> A; C -> D; D -> B;
}
```

This is a **directed** graph. Which adjacency matrix represents it, with rows meaning *from* and columns meaning *to*?
