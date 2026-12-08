---
id: m10-produces-bfs-dfs-v3
title: Trace BFS and DFS - variation 3
kind: fill_in_blank
points: 1
tags: [module-10, code-output]
blanks:
  a:
    answers: ["A B D C E"]
    match: exact
  b:
    answers: ["A B C E D"]
    match: exact
  c:
    answers: ["queue"]
    match: exact
  d:
    answers: ["stack"]
    match: exact
feedback:
  general: "BFS uses a **queue** and works outwards level by level: A's neighbors are B and D, so both come next in alphabetical order, and then the level beyond - C from B, and E from both C and D - giving A B D C E. DFS uses a **stack** and commits to one path: A to B, B to C, C to E, E to D, and then everything is visited - giving A B C E D. This graph is a **cycle** (A-B-C-E-D-A), which makes it a good test of the visited marking: DFS arrives back at A from D and must recognize it has been there, or it would loop forever. That is the single thing keeping either traversal terminating on a cyclic graph. Notice also how different the two orders are here even though every vertex has degree 2 - DFS walks the ring in one direction while BFS spreads outwards in both at once, meeting on the far side. Neighbors are taken in alphabetical order; change that and both sequences change, which is why a traversal answer is only well defined once the order is fixed."
---

```dot
graph g {
  layout=neato;
  node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.45];
  A -- B; A -- D; B -- C; C -- E; D -- E;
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
