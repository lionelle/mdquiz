---
id: m10-find-error-bfs-visited-v4
title: Find the error - the traversal that stops too soon - variation 4
kind: multiple_select
points: 1
tags: [module-10, debugging]
choices:
  - text: "Line 12 - `return` abandons the whole traversal instead of skipping one neighbor"
    correct: true
  - text: "Line 4 - the starting vertex should not be marked visited"
  - text: "Line 8 - popping from the front is the wrong end for BFS"
  - text: "Line 13 - the neighbor should be marked only once it is dequeued, not here"
  - text: "Line 14 - neighbors should be pushed to the front of the queue, not the back"
feedback:
  general: "The visited logic is right, the container is right, and the marking happens in the right place - the bug is a single wrong keyword. Line 12 uses `return` where it needs `continue`: on meeting the first already-visited neighbor it exits the entire function rather than moving on to the next neighbor in the list. On A-B, A-C, B-C starting from A, it prints A and B, then B's neighbor list reaches A, which is already visited, and the whole traversal ends - C never gets processed even though it is sitting in the queue. The symptom to recognize is a traversal that stops early and silently: no crash, no infinite loop, just missing output. And note how quickly it fires - in an **undirected** graph a vertex's neighbor list always contains the vertex it was discovered from, which is already visited, so the traversal dies on the very first neighbor of the second vertex. Even a plain three-node tree `A-B, A-C` prints only `A B`. There is no graph shape that hides this one. `continue` skips one iteration of the loop; `return` leaves the function - a distinction worth being deliberate about whenever a loop body has an early exit. The other lines are all correct as written. Line 13 marks each neighbor as it is pushed, which is the standard **mark-on-enqueue** approach and is exactly what stops a vertex entering the frontier twice - deferring it to dequeue time would be a step backwards. And line 14 pushes to the back, which is what makes this breadth-first; pushing to the front would turn it into a DFS."
---

This function should print every reachable vertex once. On the graph `A-B, A-C, B-C` starting from A it prints only `A B` - vertex C is never visited.

```c
 1  void bfs(Graph *g, int start) {
 2      Queue *q = queue_create();
 3      bool visited[MAX_V] = {false};
 4      visited[start] = true;
 5      queue_push(q, start);
 6
 7      while (!queue_empty(q)) {
 8          int v = queue_pop(q);
 9          printf("%d ", v);
10
11          for (Node *n = g->adj[v]; n != NULL; n = n->next) {
12              if (visited[n->vertex]) return;
13              visited[n->vertex] = true;
14              queue_push(q, n->vertex);
15          }
16      }
17  }
```

Select **every** statement describing something that must change.
