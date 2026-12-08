---
id: m10-matrix-to-list
title: Which adjacency list matches this matrix?
kind: multiple_choice
points: 1
tags: [module-10, diagram]
choices:
  - file: parts/m10-11-al-a.md
    correct: true
  - file: parts/m10-11-al-b.md
  - file: parts/m10-11-al-c.md
feedback:
  general: "Read the matrix a **row at a time**: row $u$ lists the vertices $u$ points to, and that row becomes $u$'s entry in the adjacency list. Row A has 1s in columns B and C, so A's list is B, C. Row B has a single 1 in column D. Row C has one in column B, and row D one in column C. The wrong options are the two standard mistakes. One is built by reading **columns** instead of rows, which gives you the edges reversed - and it is easy to spot because A ends up with no neighbors at all, even though A's row is clearly not empty. The other treats the matrix as **undirected**, adding every edge in both directions, so it has twice the edges the matrix actually contains. A quick sanity check either way: the total number of entries in the list must equal the number of 1s in the matrix, which here is five."
---

A **directed** graph is stored as this adjacency matrix, rows meaning *from* and columns meaning *to*:

```
      A  B  C  D
   A  0  1  1  0
   B  0  0  0  1
   C  0  1  0  0
   D  0  0  1  0
```

Which adjacency list represents the same graph?
