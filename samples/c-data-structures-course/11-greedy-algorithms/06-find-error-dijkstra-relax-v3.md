---
id: m11-find-error-dijkstra-relax-v3
title: Find the error - relaxation that updates the wrong vertex - variation 3
kind: multiple_select
points: 1
tags: [module-11, debugging]
choices:
  - text: "Line 3"
  - text: "Line 4"
  - text: "Line 6"
    correct: true
  - text: "Line 7"
feedback:
  general: "Line 6 writes the new distance into `dist[u]` - the vertex being relaxed **from** - instead of `dist[e->to]`, the neighbor being relaxed **to**. It must read `dist[e->to] = new_dist;`. As written, the algorithm computes the right candidate distance, correctly decides it is an improvement, and then stores it in entirely the wrong place: no neighbor is ever updated, so every vertex except the source keeps its initial infinity, while `u`'s own finalized distance gets overwritten by whatever the last comparison produced. The result is a function that appears to be doing work - the comparison on line 5 fires, the assignment on line 7 records a predecessor - and yet leaves the distance array meaningless. The mismatch between line 6 and line 7 is the tell worth training yourself to notice: line 7 indexes by `e->to` and line 6 does not, and in a correct relaxation **both** must refer to the neighbor. Lines 3 and 4 are correct, iterating the neighbors and forming the candidate as the distance to `u` plus the edge weight."
---

Once Dijkstra finalizes a vertex `u`, it updates the distance to each of `u`'s neighbors.

```c
 1  /* update the distance to every neighbor of u */
 2  void relax_neighbors(Graph *g, int u, int dist[], int prev[]) {
 3      for (Edge *e = g->adj[u]; e != NULL; e = e->next) {
 4          int new_dist = dist[u] + e->weight;
 5          if (new_dist < dist[e->to]) {
 6              dist[u] = new_dist;
 7              prev[e->to] = u;
 8          }
 9      }
10  }
```

Select **every** line that must be changed.
