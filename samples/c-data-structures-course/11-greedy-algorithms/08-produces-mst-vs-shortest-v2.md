---
id: m11-produces-mst-vs-shortest-v2
title: Greedy choices, step by step - variation 2
kind: fill_in_blank
points: 1
tags: [module-11, code-output]
blanks:
  a:
    answers: ["C"]
    match: exact
  b:
    answers: ["6"]
    match: exact
  c:
    answers: ["3"]
    match: exact
  d:
    answers: ["no"]
    match: exact
feedback:
  general: "Dijkstra's greedy step is: among the vertices not yet finalized, take the one with the smallest tentative distance. After A is processed, B is tentatively 6 and C is tentatively 1, so **C** goes next - not B, even though the edge A-B may have been examined first. That is the whole discipline: order by distance, not by discovery. Relaxing C's edges then finds A-C-B at $1 + 2 = 3$, which is half the direct edge of 6, so B is finalized at **3** and the direct A-B edge is never used in the final path. Which answers the last part: the shortest path from A to B does **not** use the direct edge between them. Note how large the improvement is here - 6 down to 3 - and that Dijkstra would have found it however small the margin was. A single edge is not automatically the cheapest route, and an algorithm that finalized B the moment it was first seen would have got this wrong, which is precisely why finalization waits until a vertex is the closest one left."
---

Using this weighted graph:

```
A --6--> B        A --1--> C        C --2--> B        B --3--> D        C --9--> D
```

- After A is processed, which vertex is finalized next? {{a}}
- What was B's tentative distance before C was processed? {{b}}
- What is B's distance after C is processed? {{c}}
- Does the shortest path from A to B use the direct A-to-B edge? Answer yes or no: {{d}}
