---
id: m10-theory-bfs-shortest-path-v4
title: BFS and shortest paths - variation 4
kind: multiple_select
points: 1
tags: [module-10, theory]
choices:
  - text: "On an unweighted graph, the first time BFS reaches a vertex is by the fewest possible edges."
    correct: true
  - text: "DFS is the natural choice for detecting a cycle, or for exploring every path exhaustively."
    correct: true
  - text: "Marking a vertex when it is **dequeued** rather than enqueued can let it enter the queue twice."
    correct: true
  - text: "BFS explores every vertex at distance 2 before any vertex at distance 3."
    correct: true
  - text: "BFS is called breadth-first because it finishes each branch before starting the next."
feedback:
  general: "The first-arrival property is the whole reason BFS matters: because the search expands one full level at a time, a vertex cannot be reached at distance 3 before every distance-2 vertex has already been seen, so the first arrival is necessarily the shortest in edges. DFS makes no such promise but has its own uses - cycle detection and exhaustive path enumeration both suit a search that commits to a branch and backtracks. The dequeue-marking point is a real implementation trap and worth recognizing: if you only mark on the way out of the queue, two different vertices can each push the same unmarked neighbor before either of them is processed, so it enters twice and is printed twice. Marking at **enqueue** time is the standard fix. The false statement inverts the definition, and the phrasing is a giveaway: finishing each branch before starting the next is **depth**-first. Breadth-first does the opposite - it finishes each *level* before going deeper, which is what 'breadth' refers to."
---

Select **every** true statement.
