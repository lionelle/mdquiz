---
id: m10-produces-graph-costs-v2
title: Space for a graph, two ways - variation 2
kind: fill_in_blank
points: 1
tags: [module-10, theory]
blanks:
  a:
    answers: ["250000"]
    match: exact
  b:
    answers: ["1500"]
    match: exact
  c:
    answers: ["list"]
    match: exact
feedback:
  general: "A matrix reserves a cell for every ordered pair, so $V = 500$ needs $500^2 = 250000$ cells whether the graph has a quarter of a million edges or three. A list stores each vertex plus each edge endpoint: with 500 vertices and 500 undirected edges - each appearing in two lists - that is $500 + 1000 = 1500$ entries. Fifteen hundred against a quarter of a million for the same graph, because this graph is **sparse**: 500 edges out of a possible 124,750. Only the list's size responds to the edge count at all; the matrix would occupy exactly the same 250000 cells if you deleted every edge, which is precisely what makes it wasteful here. That independence is occasionally an advantage - you can add any edge without allocating anything - but on a sparse graph it means storing 249,000 zeros to record 1000 ones."
---

A graph has 500 vertices and 500 undirected edges.

- An adjacency **matrix** needs how many cells? {{a}}
- An adjacency **list** stores how many entries in total, counting each undirected edge once per endpoint plus one head pointer per vertex? {{b}}
- Which representation's size **depends on the number of edges**? {{c}}

> Enter numbers with no commas, and the last answer as a single lowercase word.
