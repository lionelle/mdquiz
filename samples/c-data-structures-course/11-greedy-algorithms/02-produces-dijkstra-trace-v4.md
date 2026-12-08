---
id: m11-produces-dijkstra-trace-v4
title: Trace Dijkstra's algorithm - variation 4
kind: fill_in_blank
points: 1
tags: [module-11, code-output]
blanks:
  a:
    answers: ["4"]
    match: exact
  b:
    answers: ["2"]
    match: exact
  c:
    answers: ["5"]
    match: exact
  d:
    answers: ["A B C D"]
    match: exact
feedback:
  general: "Read the weights carefully - this graph behaves differently from the usual trace. Start at A with distance 0: B is tentatively 2, C is 4. The smallest unvisited is now **B at 2**, so B is finalized first, not C - and relaxing B gives D a tentative $2 + 3 = 5$. C is finalized next at 4; relaxing it offers B a route costing $4 + 5 = 9$, which is far worse than B's existing 2 and is rejected, and offers D $4 + 1 = 5$, which ties with the 5 already recorded and so changes nothing. D is finalized at 5. The order is A, B, C, D. Two things worth taking from this one. The direct A-to-B edge **is** the shortest route to B here, so a two-hop detour is not always better - it depends entirely on the weights. And the tie at D shows what relaxation does with an equal-cost alternative: the test is strictly *less than*, so the first route found is kept and the tie is ignored, which is why the recorded predecessor is B rather than C."
---

```dot
digraph g {
  rankdir=LR;
  node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.45];
  A -> B [label=" 2"];
  A -> C [label=" 4"];
  C -> B [label=" 5"];
  B -> D [label=" 3"];
  C -> D [label=" 1"];
}
```

Running Dijkstra's algorithm from **A**:

- The final shortest distance to **C** is {{a}}
- The final shortest distance to **B** is {{b}}
- The final shortest distance to **D** is {{c}}
- The order in which vertices are finalized is {{d}}

> Give the order as four letters separated by single spaces.
