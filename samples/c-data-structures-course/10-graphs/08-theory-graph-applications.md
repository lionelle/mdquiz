---
id: m10-theory-graph-applications
title: Modeling problems as graphs
kind: multiple_select
points: 1
tags: [module-10, theory]
choices:
  - text: "A road network is naturally a **weighted** graph, with distances or travel times on the edges."
    correct: true
  - text: "A one-way street system needs a **directed** graph."
    correct: true
  - text: "A tree is a special kind of graph - connected, with no cycles."
    correct: true
  - text: "Marking vertices visited is what stops a traversal looping forever on a cyclic graph."
    correct: true
  - text: "Every graph can be traversed with BFS but not with DFS."
feedback:
  general: "Modeling is most of the work with graphs: decide what a vertex is, what an edge means, and whether direction and weight are part of the problem. Roads have lengths, so weights; one-way streets mean an edge from A to B does not imply one from B to A, so direction. A tree is just a connected acyclic graph, which is why the traversals from Module 07 reappear here in a more general form - and why a tree traversal never needs a visited array, since with no cycles you cannot arrive anywhere twice. On a general graph you do need it, and that is the one thing that keeps a traversal terminating. There is no graph that BFS can traverse and DFS cannot: both work on any graph, they differ only in the order they visit and in which container holds the frontier."
---

Select **every** true statement.
