---
id: m11-produces-mst-vs-shortest
title: Greedy choices, step by step
kind: fill_in_blank
points: 1
tags: [module-11, code-output]
blanks:
  a:
    answers: ["C"]
    match: exact
  b:
    answers: ["4"]
    match: exact
  c:
    answers: ["3"]
    match: exact
  d:
    answers: ["no"]
    match: exact
feedback:
  general: "Dijkstra's greedy step is: among the vertices not yet finalized, take the one with the smallest tentative distance. After A is processed, B is tentatively 4 and C is tentatively 2, so **C** goes next - not B, even though the edge A-B was examined first. That is the whole discipline: order by distance, not by discovery. Relaxing C's edges then finds A-C-B at $2 + 1 = 3$, which beats the direct edge of 4, so B is finalized at **3** and the direct A-B edge is never used in the final path. Which answers the last part: the shortest path from A to B does **not** use the direct edge between them. A single edge is not automatically the cheapest route, and a greedy algorithm that finalized B when it was first seen would have got this wrong."
---

Using the same weighted graph from the Dijkstra trace:

```
A --4--> B        A --2--> C        C --1--> B        B --5--> D        C --8--> D
```

- After A is processed, which vertex is finalized next? {{a}}
- What was B's tentative distance before C was processed? {{b}}
- What is B's distance after C is processed? {{c}}
- Does the shortest path from A to B use the direct A-to-B edge? Answer yes or no: {{d}}
