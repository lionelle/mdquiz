---
id: m11-produces-dijkstra-trace-v3
title: Trace Dijkstra's algorithm - variation 3
kind: fill_in_blank
points: 1
tags: [module-11, code-output]
blanks:
  a:
    answers: ["3"]
    match: exact
  b:
    answers: ["4"]
    match: exact
  c:
    answers: ["6"]
    match: exact
  d:
    answers: ["A C B D"]
    match: exact
feedback:
  general: "Dijkstra always finalizes the unvisited vertex with the smallest known distance, then relaxes its edges. Start at A with distance 0: B is tentatively 5 via the direct edge, C is 3. The smallest unvisited is **C at 3**, so C is finalized - and relaxing it finds A to C to B costing $3 + 1 = 4$, one less than the direct edge of 5, so B improves to 4. C also offers D a tentative $3 + 7 = 10$. B is finalized at 4, and relaxing B improves D to $4 + 2 = 6$. D is finalized at 6. The margin here is worth noticing: the two-hop route to B beats the direct edge by just **one**, where in other traces the gap is larger. Dijkstra does not care how narrow the margin is - it compares and takes the smaller - but it is a reminder that you cannot judge the answer by eye. A route with more edges is often cheaper, and a route with fewer edges is never automatically shorter once weights are involved."
---

```dot
digraph g {
  rankdir=LR;
  node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.45];
  A -> B [label=" 5"];
  A -> C [label=" 3"];
  C -> B [label=" 1"];
  B -> D [label=" 2"];
  C -> D [label=" 7"];
}
```

Running Dijkstra's algorithm from **A**:

- The final shortest distance to **C** is {{a}}
- The final shortest distance to **B** is {{b}}
- The final shortest distance to **D** is {{c}}
- The order in which vertices are finalized is {{d}}

> Give the order as four letters separated by single spaces.
