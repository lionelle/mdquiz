---
id: m10-produces-bfs-dfs-v2
title: Trace BFS and DFS - variation 2
kind: fill_in_blank
points: 1
tags: [module-10, code-output]
blanks:
  a:
    answers: ["A B C D E"]
    match: exact
  b:
    answers: ["A B D C E"]
    match: exact
  c:
    answers: ["queue"]
    match: exact
  d:
    answers: ["stack"]
    match: exact
feedback:
  general: "The two traversals differ only in which container holds the frontier, and that single choice produces completely different orders. BFS uses a **queue**, so it finishes an entire level before starting the next: from A it visits B and C, then their unvisited neighbors - D from both, then E - giving A B C D E. DFS uses a **stack** (often the call stack, via recursion), so it follows one path as far as it goes before backing up: A to B, B to D, D to C, C has no unvisited neighbors except through D, so on to E - giving A B D C E. Notice that D is reachable from both B and C: BFS gets there on the second level via B, and DFS gets there by diving through B, but either way it is visited **once**, because the visited marking is what prevents a vertex being processed twice. Neighbors are taken in alphabetical order here; a different order changes the sequence, which is why a traversal answer is only well defined once you fix that."
---

```dot
graph g {
  layout=neato;
  node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.45];
  A -- B; A -- C; B -- D; C -- D; D -- E;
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
