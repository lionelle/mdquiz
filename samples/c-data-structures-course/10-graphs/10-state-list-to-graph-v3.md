---
id: m10-state-list-to-graph-v3
title: Which graph does this adjacency list describe? - variation 3
kind: multiple_choice
points: 1
tags: [module-10, diagram]
choices:
  - file: parts/m10-10-g-v3-b.md
  - file: parts/m10-10-g-v3-a.md
    correct: true
  - file: parts/m10-10-g-v3-c.md
feedback:
  general: "An undirected adjacency list records every edge twice, once from each endpoint, so collect the pairs and drop the duplicates: A-B, B-C, B-D and C-D. Four edges. Degrees are the fastest way to identify the right drawing: A has 1, B has 3, C has 2, D has 2 - so this is a triangle B-C-D with A hanging off B as a pendant. **A having degree 1 is the strongest single clue**, since only one of the options attaches A to just one other vertex. Check that A's single neighbor is B specifically, not C or D, and the answer is settled. The other two options are both four-edge graphs over the same vertices, which is exactly why counting edges alone will not distinguish them - you have to look at *which* vertices the edges join. A good habit when reading one of these is to verify consistency first: if B lists D, then D must list B, and a list where that fails is malformed rather than describing an unusual graph."
---

An **undirected** graph is stored as an adjacency list:

```
A -> B
B -> A, C, D
C -> B, D
D -> B, C
```

Which graph does this describe?
