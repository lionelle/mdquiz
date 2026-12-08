---
id: m10-matrix-to-list-v3
title: Which adjacency list matches this matrix? - variation 3
kind: multiple_choice
points: 1
tags: [module-10, diagram]
choices:
  - file: parts/m10-11-al-v3-c.md
  - file: parts/m10-11-al-v3-a.md
    correct: true
  - file: parts/m10-11-al-v3-b.md
feedback:
  general: "Read the matrix a **row at a time**: row $u$ lists the vertices $u$ points to. Row A has 1s in columns C and D, row B has one in column A, row C has one in column B, and **row D is entirely zero** - so D's list is empty. That empty entry is the most useful feature here, and it is worth being comfortable with: a vertex with no outgoing edges still appears in the adjacency list, just with nothing attached. Dropping it altogether would lose the vertex from the graph. The list built by reading **columns** instead of rows reverses every edge, and it gives D a neighbor while emptying A down to one - the giveaway is that D suddenly has an outgoing edge when its row is all zeros. The **undirected** version adds every edge in both directions, so it has eight entries where the matrix has only four 1s. The reliable check: the total number of entries in the list must equal the number of 1s in the matrix, which here is four, and a vertex's list length must equal the number of 1s in its row."
---

A **directed** graph is stored as this adjacency matrix, rows meaning *from* and columns meaning *to*:

```
      A  B  C  D
   A  0  0  1  1
   B  1  0  0  0
   C  0  1  0  0
   D  0  0  0  0
```

Which adjacency list represents the same graph?
