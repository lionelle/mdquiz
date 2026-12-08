---
id: m11-theory-dijkstra-properties-v3
title: What makes Dijkstra's algorithm greedy - variation 3
kind: multiple_select
points: 1
tags: [module-11, theory]
choices:
  - text: "The argument for finalizing the closest vertex is that any alternative route would have to pass through a vertex that is already further away."
    correct: true
  - text: "That argument breaks with **negative** weights, because a longer-looking detour can end up cheaper."
    correct: true
  - text: "Dijkstra needs a priority queue only for efficiency; scanning all vertices for the minimum also works, just more slowly."
    correct: true
  - text: "Dijkstra can be stopped early once the destination is finalized."
    correct: true
  - text: "Dijkstra requires the graph to be undirected."
feedback:
  general: "The closest-vertex argument and the non-negative-weight condition are the proof and its hypothesis, and they belong together. Dijkstra's greedy step is safe because taking the closest unfinalized vertex cannot be beaten: any other route to it would have to leave through some vertex that is *already further away*, and with non-negative weights you can never get closer by first going further. Allow a negative edge and that reasoning collapses immediately - a detour through a distant vertex can come back cheaper - which is why negative weights need Bellman-Ford instead. This is a good illustration of a proof's hypothesis being load-bearing rather than decorative. The priority queue is an optimization, not a requirement: scanning every vertex for the minimum gives $O(V^2)$, which is perfectly correct and actually preferable on a dense graph. Early termination follows from finalized distances never changing - once your destination is finalized, nothing later can improve it, so you can stop. The false statement is a restriction Dijkstra does not have: it works on directed graphs, and the road-network example that motivates it is directed."
---

Select **every** true statement.
