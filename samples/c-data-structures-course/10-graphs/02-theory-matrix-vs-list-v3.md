---
id: m10-theory-matrix-vs-list-v3
title: Adjacency matrix compared to adjacency list - variation 3
kind: multiple_select
points: 1
tags: [module-10, theory]
choices:
  - text: "A matrix always uses $O(V^2)$ space, even for a graph with no edges at all."
    correct: true
  - text: "BFS and DFS over the whole graph cost $O(V + E)$ with a list and $O(V^2)$ with a matrix."
    correct: true
  - text: "A weighted graph can be stored in a matrix by putting the weight in the cell instead of a 1."
    correct: true
  - text: "An adjacency list is always the better choice."
  - text: "The number of 1s in an undirected graph's matrix equals its number of edges."
feedback:
  general: "The traversal cost is the most consequential difference and the reason the list is the default for graph algorithms. A full BFS or DFS visits every vertex and looks at every edge, which a list does in $O(V + E)$ - it only ever walks edges that exist. A matrix forces you to scan an entire row of $V$ cells per vertex whether or not there is anything in them, so the same traversal is $O(V^2)$ regardless of how sparse the graph is. On a graph with 1000 vertices and 1000 edges that is a million cell reads against three thousand list steps. Weights slot into a matrix naturally - store the weight rather than a 1, using 0 or infinity for 'no edge' - which is one reason Dijkstra is often presented with a matrix. The two false statements: neither representation always wins, since dense graphs and frequent edge queries genuinely favor the matrix. And an undirected graph's matrix contains **twice** as many 1s as edges, because each edge appears at both `m[u][v]` and `m[v][u]` - a detail worth remembering whenever you count something in a matrix."
---

Select **every** true statement.
