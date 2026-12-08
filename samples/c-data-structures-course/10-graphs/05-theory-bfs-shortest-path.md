---
id: m10-theory-bfs-shortest-path
title: BFS and shortest paths
kind: multiple_select
points: 1
tags: [module-10, theory]
choices:
  - text: "On an **unweighted** graph, BFS finds the path with the fewest edges."
    correct: true
  - text: "BFS reaches every vertex at distance 1 before any vertex at distance 2."
    correct: true
  - text: "On a **weighted** graph, BFS may return a path that is not the cheapest."
    correct: true
  - text: "Both BFS and DFS visit every reachable vertex exactly once."
    correct: true
  - text: "DFS finds the shortest path, because it goes deep first."
feedback:
  general: "BFS expands level by level, so the first time it reaches a vertex it has used the fewest possible edges - which makes it a shortest-path algorithm on **unweighted** graphs, for free. Add weights and that guarantee collapses: a two-edge route can easily cost less than a one-edge route, and BFS counts edges rather than adding up weights, so it can return an expensive path. That gap is exactly what Dijkstra's algorithm fills. DFS gives no distance guarantee at all - it commits to one branch and may reach a vertex by a long wandering route before ever seeing the short one - so going deep first does not find shortest paths. Both traversals do visit each reachable vertex once, provided they mark vertices as visited; without that marking, a cycle sends either of them into an infinite loop."
---

Select **every** true statement.
