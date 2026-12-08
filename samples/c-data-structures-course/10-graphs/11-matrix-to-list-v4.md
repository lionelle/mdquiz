---
id: m10-matrix-to-list-v4
title: Which adjacency list matches this matrix? - variation 4
kind: multiple_choice
points: 1
tags: [module-10, diagram]
choices:
  - file: parts/m10-11-al-v4-b.md
  - file: parts/m10-11-al-v4-c.md
  - file: parts/m10-11-al-v4-a.md
    correct: true
feedback:
  general: "Read the matrix a **row at a time**: row $u$ lists the vertices $u$ points to. Each row here holds exactly one 1 - A to B, B to C, C to D, D to A - so this is a directed **cycle** and every list entry is a single vertex. Both the row reading and the column reading produce four single-entry lists, which makes this variation harder than it looks: reversing a cycle gives another cycle, so counting entries will **not** distinguish the correct answer from the transposed one. You have to check an individual edge. Row A has its 1 in column B, so A's list must be `B`; the reversed list has A pointing to D instead, which is the edge read backwards. Following the cycle in the right direction is the whole question. The **undirected** version is easier to eliminate: it adds every edge in both directions, giving each vertex two neighbors and eight entries in total, against the four 1s the matrix actually contains. That count check - list entries equal matrix 1s - remains the first thing to try, it just does not finish the job here."
---

A **directed** graph is stored as this adjacency matrix, rows meaning *from* and columns meaning *to*:

```
      A  B  C  D
   A  0  1  0  0
   B  0  0  1  0
   C  0  0  0  1
   D  1  0  0  0
```

Which adjacency list represents the same graph?
