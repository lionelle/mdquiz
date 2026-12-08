---
id: m10-produces-graph-costs
title: Space for a graph, two ways
kind: fill_in_blank
points: 1
tags: [module-10, theory]
blanks:
  a:
    answers: ["1000000"]
    match: exact
  b:
    answers: ["3000"]
    match: exact
  c:
    answers: ["matrix"]
    match: exact
feedback:
  general: "A matrix reserves a cell for every ordered pair, so $V = 1000$ needs $1000^2 = 1{,}000{,}000$ cells whether the graph has a million edges or three. A list stores each vertex plus each edge endpoint: with 1000 vertices and 1000 undirected edges - each appearing in two lists - that is $1000 + 2000 = 3000$ entries. Three thousand against a million for the same graph, because this graph is **sparse**: 1000 edges out of a possible ~500,000. That is the case where the list wins decisively. The matrix wins when the graph is dense, when you query specific edges constantly, or when $V$ is small enough that $V^2$ does not matter - and it is worth noting that for a *dense* graph the list's overhead of storing a pointer per edge can make it the larger of the two."
---

A graph has 1000 vertices and 1000 undirected edges.

- An adjacency **matrix** needs how many cells? {{a}}
- An adjacency **list** stores how many entries in total, counting each undirected edge once per endpoint plus one head pointer per vertex? {{b}}
- Which representation is wasteful for this graph? {{c}}

> Enter numbers with no commas, and the last answer as a single lowercase word.
