---
id: m11-produces-dijkstra-trace
title: Trace Dijkstra's algorithm
kind: fill_in_blank
points: 1
tags: [module-11, code-output]
blanks:
  a:
    answers: ["2"]
    match: exact
  b:
    answers: ["3"]
    match: exact
  c:
    answers: ["8"]
    match: exact
  d:
    answers: ["A C B D"]
    match: exact
feedback:
  general: "Dijkstra always finalizes the unvisited vertex with the smallest known distance, then relaxes its edges. Start at A with distance 0. Its neighbors get tentative distances: B via the direct edge is 4, C is 2. The smallest unvisited is **C at 2**, so C is finalized next - and relaxing C's edges finds A to C to B costing $2 + 1 = 3$, which beats the direct edge of 4, so B improves to 3. B is finalized next at 3, and relaxing B gives D as $3 + 5 = 8$. D is finalized at 8. The order of finalization is A, C, B, D. The improvement to B is the whole point of the trace: the direct edge was **not** the shortest route, and Dijkstra found the better two-hop path because it processes vertices in order of distance rather than in order of discovery - which is exactly what BFS cannot do once edges carry weights."
---

```dot
digraph g {
  rankdir=LR;
  node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.45];
  A -> B [label=" 4"];
  A -> C [label=" 2"];
  C -> B [label=" 1"];
  B -> D [label=" 5"];
  C -> D [label=" 8"];
}
```

Running Dijkstra's algorithm from **A**:

- The final shortest distance to **C** is {{a}}
- The final shortest distance to **B** is {{b}}
- The final shortest distance to **D** is {{c}}
- The order in which vertices are finalized is {{d}}

> Give the order as four letters separated by single spaces.
