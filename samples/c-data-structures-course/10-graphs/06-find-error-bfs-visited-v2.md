---
id: m10-find-error-bfs-visited-v2
title: Find the error - the traversal that is really a DFS - variation 2
kind: multiple_select
points: 1
tags: [module-10, debugging]
choices:
  - text: "Line 8 - it takes from the **back** of the container, so the newest vertex is processed first"
    correct: true
  - text: "Line 4 - the starting vertex should not be marked visited"
  - text: "Line 13 - neighbors are marked as they are pushed, which is wrong"
  - text: "Line 9 - printing before the neighbor loop is the wrong order"
  - text: "Line 11 - walking the adjacency list is the wrong way to find neighbors"
feedback:
  general: "This function terminates perfectly well and visits every reachable vertex exactly once - the `visited` handling is entirely correct. What is wrong is the **order**, and it comes down to one line. Line 8 pops from the *back* of the container, so the most recently added vertex is always processed next, which is last-in-first-out: a stack. That makes this an iterative **depth-first** search wearing a BFS's name, and on the graph A-B, A-C, B-D it prints A, C, B, D rather than A, B, C, D. The fix is a single change - take from the **front** - and that is genuinely the only difference between the two traversals: same visited logic, same neighbor loop, same $O(V + E)$ cost, different container discipline. The other lines are all correct. Marking the start at line 4 and each neighbor at line 13 is the standard mark-on-enqueue approach, which is exactly what prevents a vertex entering the frontier twice. Printing before the neighbor loop is the normal place to do it, and walking the adjacency list is how you find neighbors."
---

This function is meant to be a breadth-first search. It terminates and visits every reachable vertex once, but on the graph `A-B, A-C, B-D` starting from A it prints `A C B D` instead of `A B C D`.

```c
 1  void bfs(Graph *g, int start) {
 2      Queue *q = queue_create();
 3      bool visited[MAX_V] = {false};
 4      visited[start] = true;
 5      queue_push(q, start);
 6
 7      while (!queue_empty(q)) {
 8          int v = queue_pop_back(q);
 9          printf("%d ", v);
10
11          for (Node *n = g->adj[v]; n != NULL; n = n->next) {
12              if (!visited[n->vertex]) {
13                  visited[n->vertex] = true;
14                  queue_push(q, n->vertex);
15              }
16          }
17      }
18  }
```

Select **every** statement describing something that must change.
