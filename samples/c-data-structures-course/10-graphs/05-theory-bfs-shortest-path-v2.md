---
id: m10-theory-bfs-shortest-path-v2
title: BFS and shortest paths - variation 2
kind: multiple_select
points: 1
tags: [module-10, theory]
choices:
  - text: "Recording each vertex's parent as BFS discovers it lets you reconstruct the actual path, not just its length."
    correct: true
  - text: "BFS only reaches vertices in the same connected component as the start."
    correct: true
  - text: "Giving every edge weight 1 makes Dijkstra's algorithm behave like BFS."
    correct: true
  - text: "BFS finds the shortest path on a weighted graph as long as all the weights are positive."
  - text: "A DFS that happens to reach a vertex first has therefore found the shortest route to it."
feedback:
  general: "BFS gives you distances for free, and the parent-pointer trick is what turns that into a usable answer: record which vertex you came from when you first discover each one, and afterwards you can walk the parents backwards from any destination to reconstruct the whole route. Its reach is limited to the start's connected component, which is why covering a disconnected graph means restarting from each unvisited vertex. And the relationship to Dijkstra is worth seeing clearly: set every weight to 1 and Dijkstra's priority queue always dequeues in the order a plain queue would, so it degenerates into BFS - BFS is the unweighted special case. The two false statements are the same misunderstanding from different angles. Positive weights do **not** rescue BFS: it counts *edges*, not costs, so a single edge of weight 100 looks shorter to it than two edges of weight 1, and it will happily return the expensive route. That gap is exactly what Dijkstra fills. And DFS gives no distance guarantee at all - it may reach a neighbor of the start only after wandering the entire rest of the graph."
---

Select **every** true statement.
