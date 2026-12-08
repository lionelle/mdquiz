---
id: m10-find-error-bfs-visited-v3
title: Find the error - the traversal that misses the start - variation 3
kind: multiple_select
points: 1
tags: [module-10, debugging]
choices:
  - text: "Line 4 - the starting vertex is pushed without being marked visited"
    correct: true
  - text: "Line 7 - popping from the front is the wrong end for BFS"
  - text: "Line 9 - printing here visits vertices in the wrong order"
  - text: "Line 11 - the neighbor loop should start from `g->adj[start]`"
  - text: "Line 13 - marking at enqueue time is wrong; it should be at dequeue time"
feedback:
  general: "Every neighbor is guarded and marked correctly, so this looks right - and on a tree it *is* right. The gap is the start vertex itself: line 4 pushes it without setting `visited[start]`, so as far as the rest of the function is concerned the start has never been seen. On any graph where some vertex has an edge back to the start - which is to say any graph with a cycle through it - that neighbor passes the `!visited` check, the start is enqueued a **second** time, and it gets processed and printed twice. On A-B, B-C, C-A starting from A, the output is `A B C A`. It does not loop forever, because the start is marked the second time around, but it is still wrong. The fix is one line: `visited[start] = true;` alongside the push. This is the general shape of a mark-on-enqueue bug - the invariant is 'everything in the queue is marked', and the start is the one vertex that enters the queue outside the loop, so it is the one place the invariant is easy to forget. The other lines are all correct as written."
---

This function should print each reachable vertex once. On the graph `A-B, B-C, C-A` starting from A it prints `A B C A` - the start appears twice.

```c
 1  void bfs(Graph *g, int start) {
 2      Queue *q = queue_create();
 3      bool visited[MAX_V] = {false};
 4      queue_push(q, start);
 5
 6      while (!queue_empty(q)) {
 7          int v = queue_pop(q);
 8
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
