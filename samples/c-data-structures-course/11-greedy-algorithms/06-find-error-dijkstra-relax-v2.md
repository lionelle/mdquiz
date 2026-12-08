---
id: m11-find-error-dijkstra-relax-v2
title: Find the error - relaxation that subtracts the weight - variation 2
kind: multiple_select
points: 1
tags: [module-11, debugging]
choices:
  - text: "Line 3"
  - text: "Line 4"
    correct: true
  - text: "Line 5"
  - text: "Line 7"
feedback:
  general: "Line 4 subtracts the edge weight where it must add it. The candidate distance to a neighbor is the distance already established to `u` **plus** the cost of the edge from `u` to that neighbor, so the line has to read `int new_dist = dist[u] + e->weight;`. Written with a minus, every candidate is *smaller* than the true cost, so the `<` test on line 5 accepts almost everything and distances collapse - typically going negative and reporting routes far cheaper than any that exists. It is worth noticing that this bug does **not** break the algorithm's structure at all: the comparison is right, the assignment is right, the loop is right, and the code compiles and terminates. The output is simply wrong numbers, which is the hardest kind of bug to catch without a known-good answer to check against. Line 3 correctly iterates the neighbors, line 5 correctly tests whether the new route is an improvement, and line 7 correctly records the predecessor so the path can be reconstructed afterwards. A quick sanity check on any shortest-path output: no distance should ever be smaller than the lightest single edge leaving the source."
---

Once Dijkstra finalizes a vertex `u`, it updates the distance to each of `u`'s neighbors.

```c
 1  /* update the distance to every neighbor of u */
 2  void relax_neighbors(Graph *g, int u, int dist[], int prev[]) {
 3      for (Edge *e = g->adj[u]; e != NULL; e = e->next) {
 4          int new_dist = dist[u] - e->weight;
 5          if (new_dist < dist[e->to]) {
 6              dist[e->to] = new_dist;
 7              prev[e->to] = u;
 8          }
 9      }
10  }
```

Select **every** line that must be changed.
