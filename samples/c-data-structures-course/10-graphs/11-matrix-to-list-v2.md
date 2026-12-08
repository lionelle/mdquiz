---
id: m10-matrix-to-list-v2
title: Which adjacency list matches this matrix? - variation 2
kind: multiple_choice
points: 1
tags: [module-10, diagram]
choices:
  - file: parts/m10-11-al-v2-a.md
    correct: true
  - file: parts/m10-11-al-v2-b.md
  - file: parts/m10-11-al-v2-c.md
feedback:
  general: "Read the matrix a **row at a time**: row $u$ lists the vertices $u$ points to, and that row becomes $u$'s entry in the adjacency list. Row A has a single 1 in column B, row B one in column C, row C one in column A, and row D one in column A - so every vertex has exactly one outgoing edge, and the list has four single-entry rows. The interesting feature is column A, which has **two** 1s: both C and D point at A, so A has in-degree 2 while every out-degree is 1. That asymmetry is what the wrong options destroy. The list built by reading **columns** instead of rows reverses every edge, so A ends up with two neighbors and D with none - and D having an empty list when its row clearly contains a 1 is the fastest way to spot that mistake. The other wrong list treats the matrix as **undirected**, adding every edge in both directions, so it has eight entries where the matrix has only four 1s. A reliable check either way: the total number of entries in the list must equal the number of 1s in the matrix, which here is four."
---

A **directed** graph is stored as this adjacency matrix, rows meaning *from* and columns meaning *to*:

```
      A  B  C  D
   A  0  1  0  0
   B  0  0  1  0
   C  1  0  0  0
   D  1  0  0  0
```

Which adjacency list represents the same graph?
