---
id: m10-match-graph-terms-v4
title: Match each graph term to how you spot it - variation 4
kind: matching
points: 1
tags: [module-10, theory]
pairs:
  - left: "Degree of a vertex"
    right: "Count the 1s in that vertex's row of the matrix"
  - left: "Isolated vertex"
    right: "A row of all zeros, and an empty adjacency list entry"
  - left: "Undirected graph"
    right: "The matrix is symmetric about its diagonal"
  - left: "Total number of edges, undirected"
    right: "Count all the 1s in the matrix and halve it"
distractors: ["Count the rows of the matrix", "Look for a value greater than 1 anywhere in the matrix"]
feedback:
  general: "Reading properties straight off a representation is a practical skill, and each of these is a one-line check. Degree is the count of 1s in a row, since each 1 marks an edge leaving that vertex. An isolated vertex therefore shows up as an all-zero row, and correspondingly as an empty list. Symmetry about the diagonal is the signature of an **undirected** graph, because every edge is recorded in both directions - which is also why counting the 1s and halving gives the edge count, and why forgetting to halve is the most common counting error here. The two unused options are worth rejecting. Counting rows gives you $V$, the number of **vertices**, not anything about edges. And a value greater than 1 does not appear in a plain adjacency matrix at all: cells are 0 or 1 in an unweighted graph, and in a **weighted** one a larger value means an edge's cost rather than several edges - so it tells you the graph is weighted, not that anything is unusual about its structure."
---

Match each thing you might want to know to the way you read it off an adjacency matrix. Not every method is used.
