---
id: m10-theory-bfs-shortest-path-v3
title: BFS and shortest paths - variation 3
kind: multiple_select
points: 1
tags: [module-10, theory]
choices:
  - text: "Without a visited check, BFS on a cyclic graph enqueues vertices forever."
    correct: true
  - text: "BFS and DFS visit exactly the same **set** of vertices, differing only in order."
    correct: true
  - text: "Swapping BFS's queue for a stack turns it into (an iterative) DFS."
    correct: true
  - text: "BFS is $O(V + E)$ with an adjacency list."
    correct: true
  - text: "BFS uses less memory than DFS on every graph."
feedback:
  general: "The core facts about the traversals are all here, and the queue-versus-stack swap is the one that makes them click: the *code* for BFS and DFS is the same except for the container holding the frontier. A queue takes the oldest vertex first, so the search spreads outwards level by level; a stack takes the newest, so it dives. Everything else - the visited marking, the neighbor loop, the $O(V + E)$ cost - is identical, and both reach exactly the same set of vertices, namely the start's connected component. The visited check is what makes either of them terminate on a cyclic graph; without it a cycle feeds vertices back into the frontier indefinitely. The false statement is a memory claim that goes the wrong way as often as not. BFS's queue can hold an entire level at once, which on a wide, shallow graph means most of the vertices; DFS's stack holds one root-to-leaf path, which on that same graph is very short. On a long thin graph the situation reverses. Neither dominates - it depends on whether the graph is wide or deep."
---

Select **every** true statement.
