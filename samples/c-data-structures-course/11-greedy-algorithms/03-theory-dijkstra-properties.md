---
id: m11-theory-dijkstra-properties
title: What makes Dijkstra's algorithm greedy
kind: multiple_select
points: 1
tags: [module-11, theory]
choices:
  - text: "At each step it finalizes the unvisited vertex with the smallest known distance."
    correct: true
  - text: "Once a vertex is finalized, its distance is never changed again."
    correct: true
  - text: "It uses a priority queue to find the next closest vertex efficiently."
    correct: true
  - text: "It can improve a vertex's tentative distance before that vertex is finalized."
    correct: true
  - text: "It works correctly on graphs with negative edge weights."
feedback:
  general: "The greedy step is the choice of which vertex to finalize: always the closest one still outstanding. The claim that makes this valid is that no shorter route to that vertex can exist, because any alternative would have to pass through some other unvisited vertex that is already *further* away - and with non-negative weights, going further away first can never lead somewhere closer. That is why finalized distances are never revised, and it is precisely the argument that fails with **negative** edges, where a longer-looking detour can end up cheaper. Before a vertex is finalized its distance is only tentative and may improve several times, which is what relaxation does. A priority queue makes 'find the smallest tentative distance' cheap, which is why the module builds a heap first."
---

Select **every** true statement.
