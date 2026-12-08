---
id: m11-theory-dijkstra-properties-v4
title: What makes Dijkstra's algorithm greedy - variation 4
kind: multiple_select
points: 1
tags: [module-11, theory]
choices:
  - text: "Every vertex starts at infinity except the source, which starts at 0."
    correct: true
  - text: "Once a vertex is finalized, its distance is never changed again."
    correct: true
  - text: "A vertex unreachable from the source still has distance infinity when the algorithm ends."
    correct: true
  - text: "Because it is greedy, Dijkstra may return a path that is merely good rather than shortest."
  - text: "The greedy choice is which **edge** to add next, rather than which vertex to finalize."
feedback:
  general: "The initialization carries real information: infinity means 'no route known yet', and it is what makes the first comparison work, since any real distance beats it. It also gives you the answer for unreachable vertices for free - if nothing ever relaxes into a vertex, its distance is still infinity at the end, which is the correct report that no path exists rather than an error. Finalized distances never changing is the property the greedy step buys, and it is what permits stopping early once your destination is done. The two false statements are worth separating carefully. Dijkstra is greedy **and** optimal on non-negative weights - greedy does not imply approximate, and this is the module's headline example of a greedy algorithm that is provably exact. And the greedy choice is about **vertices**, not edges: Dijkstra picks the closest unfinalized vertex and then relaxes all of its edges. An algorithm whose greedy choice is the cheapest available *edge* is a minimum-spanning-tree algorithm, which solves a different problem."
---

Select **every** true statement.
