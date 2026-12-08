---
id: m10-theory-matrix-vs-list-v4
title: Adjacency matrix compared to adjacency list - variation 4
kind: multiple_select
points: 1
tags: [module-10, theory]
choices:
  - text: "Finding a vertex's degree is $O(V)$ in a matrix and proportional to the degree itself in a list."
    correct: true
  - text: "Checking 'is there an edge from u to v' is $O(1)$ in a matrix and $O(V)$ in the worst case with a list."
    correct: true
  - text: "A directed graph's matrix is generally not symmetric."
    correct: true
  - text: "An adjacency list cannot represent a directed graph."
  - text: "Because a matrix is a 2-D array, it gives $O(1)$ access to a vertex's *list* of neighbors."
feedback:
  general: "The two representations are near-mirror images, and lining up the same operation on both is the clearest way to see it. Edge lookup is the matrix's strength - one array access, $O(1)$ - while a list must walk the chain for that vertex, $O(V)$ in the worst case. Degree runs the other way: a list knows it by its own length, whereas a matrix must count the 1s across a whole row. Direction is represented naturally in both: a matrix simply has `m[u][v] = 1` without `m[v][u]`, and a list has `v` in `u`'s list without `u` in `v`'s - which is exactly why a directed graph's matrix is generally asymmetric, and why a symmetric one should make you suspect the graph is undirected. Getting a vertex's *list* of neighbors in constant time is the interesting false one, because the $O(1)$ part is half right: the matrix gives $O(1)$ access to a **cell**, and even to the start of a row, but a row is not a list of neighbors - it is $V$ cells that you must scan to find out which ones are 1s. Getting the actual neighbors out is $O(V)$, and that gap is what makes the matrix slow for traversal."
---

Select **every** true statement.
