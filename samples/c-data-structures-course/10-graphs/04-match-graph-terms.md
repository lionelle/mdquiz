---
id: m10-match-graph-terms
title: Match each graph term to its meaning
kind: matching
points: 1
tags: [module-10, theory]
pairs:
  - left: "Vertex"
    right: "A node in the graph"
  - left: "Edge"
    right: "A connection between two vertices"
  - left: "Degree"
    right: "How many edges touch a given vertex"
  - left: "Directed graph"
    right: "Edges have a direction; A to B does not imply B to A"
  - left: "Weighted graph"
    right: "Each edge carries a cost or distance"
  - left: "Sparse graph"
    right: "Far fewer edges than the maximum possible"
distractors: ["A vertex with no edges at all", "A graph with no cycles"]
feedback:
  general: "This is the vocabulary the rest of the graph work depends on. Vertices and edges are the two things a graph is made of, and degree counts the edges at a vertex - the number of 1s in that row of an adjacency matrix. Direction and weight are independent properties you can add: a road network is weighted (distances) and often directed (one-way streets), while a friendship graph is usually undirected and unweighted. Sparse means $E$ is far below the $V^2$ maximum, and it is the condition that makes an adjacency list worth using. The two unused descriptions are real terms - an isolated vertex, and an acyclic graph - just not the ones being matched."
---

Match each term to its meaning. Not every description is used.
