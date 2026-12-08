---
id: m11-produces-dijkstra-trace-v2
title: Trace Dijkstra's algorithm - variation 2
kind: fill_in_blank
points: 1
tags: [module-11, code-output]
blanks:
  a:
    answers: ["1"]
    match: exact
  b:
    answers: ["3"]
    match: exact
  c:
    answers: ["6"]
    match: exact
  d:
    answers: ["A C B D"]
    match: exact
feedback:
  general: "Dijkstra always finalizes the unvisited vertex with the smallest known distance, then relaxes its edges. Start at A with distance 0. Its neighbors get tentative distances: B via the direct edge is 6, C is 1. The smallest unvisited is **C at 1**, so C is finalized next - and relaxing C's edges finds A to C to B costing $1 + 2 = 3$, which beats the direct edge of 6, so B improves to 3. It also gives D a tentative $1 + 9 = 10$. B is finalized next at 3, and relaxing B improves D to $3 + 3 = 6$. D is finalized at 6. The order of finalization is A, C, B, D. Notice that D's distance improved **twice** before it was finalized - 10 from C, then 6 from B - which is exactly what tentative means: a distance can be revised any number of times until its vertex is chosen, and never afterwards. The direct A-to-B edge, at 6, is never part of the answer."
---

```dot
digraph g {
  rankdir=LR;
  node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.45];
  A -> B [label=" 6"];
  A -> C [label=" 1"];
  C -> B [label=" 2"];
  B -> D [label=" 3"];
  C -> D [label=" 9"];
}
```

Running Dijkstra's algorithm from **A**:

- The final shortest distance to **C** is {{a}}
- The final shortest distance to **B** is {{b}}
- The final shortest distance to **D** is {{c}}
- The order in which vertices are finalized is {{d}}

> Give the order as four letters separated by single spaces.
