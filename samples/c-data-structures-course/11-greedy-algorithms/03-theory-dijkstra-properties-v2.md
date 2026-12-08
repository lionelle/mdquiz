---
id: m11-theory-dijkstra-properties-v2
title: What makes Dijkstra's algorithm greedy - variation 2
kind: multiple_select
points: 1
tags: [module-11, theory]
choices:
  - text: "A vertex's tentative distance may be improved several times before it is finalized."
    correct: true
  - text: "Recording each vertex's predecessor is what lets the path itself be reconstructed, not just its length."
    correct: true
  - text: "With every edge weight set to 1, Dijkstra behaves like BFS - it finalizes vertices in order of distance from the source."
    correct: true
  - text: "Dijkstra finalizes vertices in the order it first discovers them."
  - text: "Relaxing an edge always lowers the target's distance."
feedback:
  general: "Relaxation is a *proposal*, not an update: it computes the cost of reaching `v` through `u` and adopts it **only if** that is smaller than what is already recorded. So most relaxations change nothing at all, which is why relaxing an edge does not always lower the target's distance, and a vertex's distance may be improved several times - or never - before its turn comes. The predecessor array is the piece students most often leave out: distances alone tell you the shortest path *costs* 6, and only the `prev` chain tells you which route that was. Walking it backwards from the destination reconstructs the whole path. The BFS relationship is worth holding on to: with unit weights, distance and edge count coincide, so the priority queue hands back vertices in the same distance order a plain queue would, and Dijkstra degenerates into BFS - BFS is the unweighted special case. (Which of two *equally* distant vertices comes out first depends on how each breaks ties, so the orders match by distance rather than element for element.) The other false statement is the one this whole module turns on. Dijkstra finalizes in order of **distance**, not discovery: B is usually discovered first via the direct edge and still finalized second, because C turned out to be closer."
---

Select **every** true statement.
