---
id: m10-state-list-to-graph-v4
title: Which graph does this adjacency list describe? - variation 4
kind: multiple_choice
points: 1
tags: [module-10, diagram]
choices:
  - file: parts/m10-10-g-v4-b.md
  - file: parts/m10-10-g-v4-c.md
  - file: parts/m10-10-g-v4-a.md
    correct: true
feedback:
  general: "An undirected adjacency list records every edge twice, once from each endpoint, so collect the pairs and drop the duplicates: A-B, A-C, B-C and C-D. Four edges. The degrees are A 2, B 2, C 3, D 1 - so this is a triangle A-B-C with D hanging off **C** as a pendant. The pendant is where all the discrimination is, and it is worth being precise about it: D has degree 1 and its single neighbor is C, so any drawing that attaches D to A or B is wrong even if it has the right number of edges. Both wrong options do have four edges, which is exactly why counting is not enough. A quick check that catches most misreadings: the total number of entries in the list is 8, always twice the edge count for an undirected graph, and the vertex whose list has one entry is the pendant. And verify consistency as you go - if C lists D then D must list C, and a list where that fails is malformed rather than describing an unusual graph."
---

An **undirected** graph is stored as an adjacency list:

```
A -> B, C
B -> A, C
C -> A, B, D
D -> C
```

Which graph does this describe?
