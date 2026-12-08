---
id: m11-find-error-dijkstra-relax
title: Find the error - relaxation that never improves anything
kind: multiple_select
points: 1
tags: [module-11, debugging]
choices:
  - text: "Line 5"
    correct: true
  - text: "Line 3"
  - text: "Line 4"
  - text: "Line 7"
feedback:
  general: "Line 5 has the comparison backwards. Relaxation asks whether the route *through* `u` is **shorter** than the best route to `v` found so far, so the test must be `if (new_dist < dist[v])`. Written as `>`, it only ever replaces a distance with a longer one, so distances grow instead of shrinking and the algorithm returns nonsense - often reporting the first path it happened to find rather than the shortest. Line 3 correctly iterates the neighbors, line 4 correctly forms the candidate distance as the distance to `u` plus the edge weight, and line 7 correctly records the predecessor so the path itself can be reconstructed afterwards. This is worth writing out slowly whenever you implement Dijkstra, because the code compiles either way and the output looks plausible."
---

Once Dijkstra finalizes a vertex `u`, it updates the distance to each of `u`'s neighbors.

```c
 1  /* update the distance to every neighbor of u */
 2  void relax_neighbors(Graph *g, int u, int dist[], int prev[]) {
 3      for (Edge *e = g->adj[u]; e != NULL; e = e->next) {
 4          int new_dist = dist[u] + e->weight;
 5          if (new_dist > dist[e->to]) {
 6              dist[e->to] = new_dist;
 7              prev[e->to] = u;
 8          }
 9      }
10  }
```

Select **every** line that must be changed.
