---
id: m10-produces-bfs-dfs-v4
title: Trace BFS and DFS - variation 4
kind: fill_in_blank
points: 1
tags: [module-10, code-output]
blanks:
  a:
    answers: ["A B C D E"]
    match: exact
  b:
    answers: ["A B E C D"]
    match: exact
  c:
    answers: ["queue"]
    match: exact
  d:
    answers: ["stack"]
    match: exact
feedback:
  general: "This graph shows the two traversals at their most different. A has three neighbors - B, C and D - so BFS, using a **queue**, takes all three before going deeper, then reaches E on the next level: A B C D E. DFS, using a **stack**, takes only B and immediately dives: A to B, B to E, E to C (its other neighbor), and C's neighbors are already visited, so it backtracks all the way to A to pick up D last - giving A B E C D. Notice where D ends up. It is **adjacent to the start vertex**, one edge away, and DFS visits it last of all, after wandering three edges deep and coming back. That is the clearest possible demonstration of why DFS gives no distance guarantee and BFS does: BFS reached D on its first level, as the distance says it should. It is also why BFS is the basis for unweighted shortest paths and DFS is not. Neighbors are taken in alphabetical order; changing that changes both sequences."
---

```dot
graph g {
  layout=neato;
  node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.45];
  A -- B; A -- C; A -- D; B -- E; C -- E;
}
```

Starting at **A**, and visiting neighbors in alphabetical order:

- Breadth-first search visits: {{a}}
- Depth-first search visits: {{b}}
- BFS keeps the vertices still to be visited in a {{c}}
- DFS keeps the vertices still to be visited in a {{d}}

> DFS here is the **recursive** form: follow one neighbor all the way down before trying the next.
>
> Give the traversals as five letters separated by single spaces, and the containers as single lowercase words.
