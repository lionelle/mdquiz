---
id: m11-find-error-dijkstra-relax-v4
title: Find the error - correct distances, broken paths - variation 4
kind: multiple_select
points: 1
tags: [module-11, debugging]
choices:
  - text: "Line 3"
  - text: "Line 4"
  - text: "Line 5"
  - text: "Line 7"
    correct: true
feedback:
  general: "This one is worth reading twice, because the **distances it produces are completely correct**. Lines 3 to 6 form a textbook relaxation: iterate the neighbors, add the edge weight to the distance already established, accept the candidate if it improves on what is recorded, store it. Every shortest-path *length* Dijkstra reports will be right. Line 7 is the bug, and it only affects path reconstruction: `prev[e->to] = e->to;` records each vertex as its own predecessor, when it must record the vertex you arrived **from** - `prev[e->to] = u;`. Walking the `prev` chain backwards from a destination then loops on that destination forever instead of stepping back towards the source, so you get the right cost and no usable route. That split is the thing to take away: `dist` and `prev` are updated together and answer different questions, so a test that only checks distances passes completely while the feature anyone actually wanted - *which way do I go?* - is broken. If you are implementing this, test the reconstructed path, not just its length."
---

Once Dijkstra finalizes a vertex `u`, it updates the distance to each of `u`'s neighbors.

```c
 1  /* update the distance to every neighbor of u */
 2  void relax_neighbors(Graph *g, int u, int dist[], int prev[]) {
 3      for (Edge *e = g->adj[u]; e != NULL; e = e->next) {
 4          int new_dist = dist[u] + e->weight;
 5          if (new_dist < dist[e->to]) {
 6              dist[e->to] = new_dist;
 7              prev[e->to] = e->to;
 8          }
 9      }
10  }
```

Select **every** line that must be changed.
