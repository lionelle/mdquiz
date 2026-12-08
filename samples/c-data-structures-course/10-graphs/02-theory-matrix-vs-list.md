---
id: m10-theory-matrix-vs-list
title: Adjacency matrix compared to adjacency list
kind: multiple_select
points: 1
tags: [module-10, theory]
choices:
  - text: "An adjacency matrix always uses $O(V^2)$ space, however few edges there are."
    correct: true
  - text: "Checking whether a specific edge exists is $O(1)$ in a matrix."
    correct: true
  - text: "An adjacency list uses $O(V + E)$ space, so it suits sparse graphs."
    correct: true
  - text: "Listing all neighbors of a vertex is $O(V)$ in a matrix, because the whole row must be scanned."
    correct: true
  - text: "An adjacency list is always the better choice."
feedback:
  general: "The matrix reserves a cell for every possible edge, so its space is $O(V^2)$ whether the graph is complete or almost empty - for a sparse graph that is mostly zeros. What it buys is instant edge lookup: 'is there an edge from u to v' is one array access. The list stores only the edges that exist, $O(V + E)$, which is a large saving when $E$ is much smaller than $V^2$, and it makes iterating a vertex's neighbors proportional to how many it actually has. The trade runs the other way for the matrix there: finding all neighbors means scanning an entire row of $V$ cells regardless. So neither wins outright - dense graph and frequent edge queries favor the matrix, sparse graph and traversal favor the list, which is why the module builds both."
---

Select **every** true statement.
