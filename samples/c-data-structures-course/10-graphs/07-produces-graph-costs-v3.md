---
id: m10-produces-graph-costs-v3
title: Space for a graph, two ways - variation 3
kind: fill_in_blank
points: 1
tags: [module-10, theory]
blanks:
  a:
    answers: ["4000000"]
    match: exact
  b:
    answers: ["8000"]
    match: exact
  c:
    answers: ["matrix"]
    match: exact
feedback:
  general: "A matrix reserves a cell for every ordered pair, so $V = 2000$ needs $2000^2 = 4000000$ cells - four million, regardless of how many edges exist. A list stores each vertex plus each edge endpoint: 2000 vertices and 3000 undirected edges, each appearing in two lists, gives $2000 + 6000 = 8000$ entries. Four million against eight thousand is a factor of 500, and the reason is that this graph is **sparse** - 3000 edges out of a possible 1,999,000, well under one percent. Notice how the gap grows with $V$: at 1000 vertices the ratio was about 300, and doubling $V$ to 2000 quadrupled the matrix while merely doubling the list. That is $O(V^2)$ against $O(V + E)$ playing out in concrete numbers, and it is why the adjacency list is the default for large real-world graphs such as road networks and social graphs, which are almost always sparse."
---

A graph has 2000 vertices and 3000 undirected edges.

- An adjacency **matrix** needs how many cells? {{a}}
- An adjacency **list** stores how many entries in total, counting each undirected edge once per endpoint plus one head pointer per vertex? {{b}}
- Which representation is wasteful for this graph? {{c}}

> Enter numbers with no commas, and the last answer as a single lowercase word.
