---
id: m10-match-graph-terms-v2
title: Match each graph term to its meaning - variation 2
kind: matching
points: 1
tags: [module-10, theory]
pairs:
  - left: "Path"
    right: "A sequence of vertices where each consecutive pair is joined by an edge"
  - left: "Cycle"
    right: "A path that returns to where it started"
  - left: "Connected graph"
    right: "Every vertex is reachable from every other"
  - left: "Dense graph"
    right: "The number of edges is close to the maximum possible"
  - left: "Isolated vertex"
    right: "A vertex with no edges at all, and therefore degree 0"
distractors: ["Each edge carries a cost or distance", "Edges have a direction, so A to B does not imply B to A"]
feedback:
  general: "These are the structural terms, as opposed to the ones describing what an edge carries. A path is the basic notion of getting from one vertex to another, and a cycle is a path that comes back - which is precisely the thing that forces a traversal to keep a `visited` array, since without cycles you could never arrive anywhere twice. Connectedness is a property of the whole graph and it matters practically: a BFS from one vertex only reaches its own connected component, so on a disconnected graph you have to restart the traversal from each unvisited vertex to cover everything. Dense is the opposite of sparse and it is the condition under which an adjacency matrix stops being wasteful. An isolated vertex is a useful edge case to keep in mind - it has an entry in the adjacency list with an empty neighbor list, and a row of all zeros in the matrix. The two unused descriptions define **weighted** and **directed**, which are properties of the edges rather than of the graph's shape."
---

Match each term to its meaning. Not every description is used.
