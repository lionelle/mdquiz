---
id: m10-state-list-to-graph
title: Which graph does this adjacency list describe?
kind: multiple_choice
points: 1
tags: [module-10, diagram]
choices:
  - file: parts/m10-10-g-a.md
    correct: true
  - file: parts/m10-10-g-b.md
  - file: parts/m10-10-g-c.md
feedback:
  general: "An undirected adjacency list records every edge twice, once from each endpoint, so the quickest way to read it is to collect the pairs and drop the duplicates: A-B, A-C, B-C and B-D. Four edges, and the degrees fall straight out of the list lengths - A has 2, B has 3, C has 2, D has 1. Degree is the fastest way to eliminate the wrong options here. **D has degree 1 and its single neighbor is B**, so any graph where D attaches to C is wrong: one hangs D off C alone, and the other attaches D to both B and C while dropping the B-C edge. A good habit when reading one of these is to check consistency first - if B lists D, then D must list B, and a list where that fails is malformed rather than describing an unusual graph."
---

An **undirected** graph is stored as an adjacency list:

```
A -> B, C
B -> A, C, D
C -> A, B
D -> B
```

Which graph does this describe?
