---
id: m11-produces-mst-vs-shortest-v3
title: Greedy choices, step by step - variation 3
kind: fill_in_blank
points: 1
tags: [module-11, code-output]
blanks:
  a:
    answers: ["C"]
    match: exact
  b:
    answers: ["5"]
    match: exact
  c:
    answers: ["4"]
    match: exact
  d:
    answers: ["no"]
    match: exact
feedback:
  general: "Dijkstra's greedy step is: among the vertices not yet finalized, take the one with the smallest tentative distance. After A is processed, B is tentatively 5 and C is tentatively 3, so **C** goes next. Relaxing C's edges finds A-C-B at $3 + 1 = 4$, which beats the direct edge of 5 by exactly one, so B is finalized at **4** and the direct A-B edge is not part of the answer. The narrow margin is the point of this version: the improvement is a single unit, and it would be entirely reasonable to glance at a 5 and a 3-plus-1 and call them close enough. Dijkstra does not estimate - it compares and takes the smaller, and the shortest path is the shortest path however slim the margin. It is also worth noticing that had the C-to-B edge been weight 2 instead of 1, the two routes would have tied at 5 and the relaxation's strict `<` test would have kept the direct edge, since a tie is not an improvement. Small changes in weight change the answer, which is why these have to be traced rather than eyeballed."
---

Using this weighted graph:

```
A --5--> B        A --3--> C        C --1--> B        B --2--> D        C --7--> D
```

- After A is processed, which vertex is finalized next? {{a}}
- What was B's tentative distance before C was processed? {{b}}
- What is B's distance after C is processed? {{c}}
- Does the shortest path from A to B use the direct A-to-B edge? Answer yes or no: {{d}}
