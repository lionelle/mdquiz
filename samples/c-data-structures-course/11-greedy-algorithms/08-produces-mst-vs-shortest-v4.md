---
id: m11-produces-mst-vs-shortest-v4
title: Greedy choices, step by step - variation 4
kind: fill_in_blank
points: 1
tags: [module-11, code-output]
blanks:
  a:
    answers: ["B"]
    match: exact
  b:
    answers: ["2"]
    match: exact
  c:
    answers: ["5"]
    match: exact
  d:
    answers: ["yes"]
    match: exact
feedback:
  general: "Read the weights carefully - this graph does not behave like the usual example. After A is processed, B is tentatively 2 and C is tentatively 4, so the closest unfinalized vertex is **B**, and B is finalized first at 2 - note that B's distance is therefore never *tentative* by the time C is looked at, which is the opposite of what happens in the other traces. C is finalized afterwards at 4, and when its edges are relaxed the route A-C-B costs $4 + 5 = 9$, which is far worse than B's existing 2, so that relaxation is **rejected** and B's distance stays at 2. D is the interesting one: B offered it $2 + 3 = 5$ and C offers $4 + 1 = 5$ as well, an exact tie - and because relaxation tests *strictly less than*, the tie changes nothing and D finalizes at 5 by the route found first. Which answers the last part: here the shortest path from A to B really does use the direct edge, so the answer is yes. That is the contrast worth drawing with the other traces in this family. A two-hop detour is not automatically cheaper - it depends entirely on the weights - and the reason Dijkstra gets both cases right without knowing in advance which it is looking at is that it never assumes. It compares every candidate route against the best one so far and keeps whichever is smaller, and a finalized distance is never revised because no remaining vertex could offer a shorter way in."
---

Using this weighted graph:

```
A --2--> B        A --4--> C        C --5--> B        B --3--> D        C --1--> D
```

- After A is processed, which vertex is finalized next? {{a}}
- What is B's distance at the moment it is finalized? {{b}}
- What is D's shortest distance when the algorithm finishes? {{c}}
- Does the shortest path from A to B use the direct A-to-B edge? Answer yes or no: {{d}}
