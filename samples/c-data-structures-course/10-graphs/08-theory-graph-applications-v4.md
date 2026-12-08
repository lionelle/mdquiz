---
id: m10-theory-graph-applications-v4
title: Modeling problems as graphs - variation 4
kind: multiple_select
points: 1
tags: [module-10, theory]
choices:
  - text: "A tree with $V$ vertices has exactly $V - 1$ edges."
    correct: true
  - text: "Marking vertices visited is what stops a traversal looping forever on a cyclic graph."
    correct: true
  - text: "A tree is a graph, but not every graph is a tree."
    correct: true
  - text: "A graph with $V$ vertices can have at most $V$ edges."
  - text: "Every graph can be traversed with BFS but not with DFS."
feedback:
  general: "The edge count of a tree is worth knowing because it is exact rather than approximate: a connected acyclic graph on $V$ vertices has precisely $V - 1$ edges, and adding any further edge necessarily creates a cycle. That single fact is what makes a tree the *minimal* connected graph and is the basis of the minimum spanning tree work in Module 11. Trees are graphs with two extra guarantees - connected and acyclic - so the containment goes one way only, and the second guarantee is what lets a tree traversal skip the `visited` array that a general graph traversal requires. The two false statements: the maximum edge count is $V(V-1)/2$ for an undirected simple graph, not $V$ - a graph on 100 vertices can have 4950 edges, which is exactly the dense case where a matrix beats a list. And both traversals work on any graph; they differ only in the order they visit and in whether the frontier is held in a queue or a stack."
---

Select **every** true statement.
