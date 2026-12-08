---
id: m10-theory-matrix-vs-list-v2
title: Adjacency matrix compared to adjacency list - variation 2
kind: multiple_select
points: 1
tags: [module-10, theory]
choices:
  - text: "Listing a vertex's neighbors in an adjacency list costs time proportional to how many it actually has."
    correct: true
  - text: "A matrix for an undirected graph is symmetric, so half of it is redundant."
    correct: true
  - text: "For a **dense** graph the matrix can use less memory than the list, because a list entry carries a pointer."
    correct: true
  - text: "Adding a new vertex is cheaper in a list than in a matrix."
    correct: true
  - text: "Deleting an edge is $O(1)$ in both representations."
feedback:
  general: "Most of these follow from one fact: the matrix reserves space for every *possible* edge while the list stores only the ones that exist. So iterating a vertex's neighbors is proportional to its degree in a list and always $O(V)$ in a matrix, and adding a vertex means one more list head against reallocating the whole $V \\times V$ grid. The symmetry point is a genuine inefficiency worth knowing: an undirected graph's matrix has `m[u][v] == m[v][u]` everywhere, so half the cells duplicate the other half, and implementations that care store only the triangle. The density statement is the one that stops this being a one-sided comparison: a list entry is a node holding a vertex id **and** a next pointer, easily 16 bytes, whereas a matrix cell can be a single byte or even a bit - so on a near-complete graph the list can genuinely be the larger structure. The false statement is about deletion. Removing an edge in a matrix is $O(1)$ - set one cell to 0 - but in a list you must **search** the relevant list for the neighbor, which is $O(V)$ in the worst case, and for an undirected graph you have to do it twice."
---

Select **every** true statement.
