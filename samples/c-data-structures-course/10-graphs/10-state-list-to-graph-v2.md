---
id: m10-state-list-to-graph-v2
title: Which graph does this adjacency list describe? - variation 2
kind: multiple_choice
points: 1
tags: [module-10, diagram]
choices:
  - file: parts/m10-10-g-v2-a.md
    correct: true
  - file: parts/m10-10-g-v2-b.md
  - file: parts/m10-10-g-v2-c.md
feedback:
  general: "An undirected adjacency list records every edge twice, once from each endpoint, so the quickest way to read it is to collect the pairs and drop the duplicates: A-B, A-D, B-C and C-D. Four edges, and every vertex has degree exactly 2 - which is the giveaway that this graph is a **cycle**, A to B to C to D and back to A. Uniform degree 2 is a strong structural signature and it eliminates both wrong options immediately, since each of them has a vertex of degree 1 or 3. If you want to be more specific, check a single pair: A lists B and D but **not** C, so any graph drawing an A-C edge is wrong. A good habit when reading one of these is to verify consistency first - if B lists C, then C must list B, and a list where that fails is malformed rather than describing an unusual graph. Note also that the total number of entries, 8, is twice the number of edges, which is always true for an undirected list and a quick way to count edges without drawing anything."
---

An **undirected** graph is stored as an adjacency list:

```
A -> B, D
B -> A, C
C -> B, D
D -> A, C
```

Which graph does this describe?
