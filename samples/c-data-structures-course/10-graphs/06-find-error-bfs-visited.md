---
id: m10-find-error-bfs-visited
title: Find the error - the traversal that never stops
kind: multiple_select
points: 1
tags: [module-10, debugging]
choices:
  - text: "Line 12 - neighbors are enqueued without checking whether they were already seen"
    correct: true
  - text: "Line 8 - a vertex is marked visited when it comes *off* the queue, not when it goes on"
    correct: true
  - text: "Line 4 - the starting vertex is enqueued without being marked visited"
    correct: true
  - text: "Line 7 - popping from the front of the queue is the wrong end for BFS"
  - text: "Line 11 - walking the adjacency list is the wrong way to find neighbors"
feedback:
  general: "The `visited` array is written but never consulted, so on any graph with a cycle this queues vertices forever. Fixing it properly takes all three marked lines, and the reason is worth understanding. Guarding line 12 with `if (!visited[...])` is the obvious step, but it is not enough on its own: with marking still happening at *dequeue* time, a vertex can pass the guard and be enqueued twice before it is ever processed. Consider A-B, A-C, B-C: pop A, push B and C; pop B, C is still unmarked, so C is queued a second time. There is more than one way to make this terminate - a guard right after the pop would also work - but the standard fix, and the one asked for here, is **mark at enqueue, not at dequeue** - so line 4 marks the start, line 12 marks each neighbor as it is pushed, and line 8 disappears. Lines 7 and 11 are correct: BFS pops from the front (popping from the back would make it a DFS), and walking the adjacency list is exactly how you find neighbors."
---

```c
 1  void bfs(Graph *g, int start) {
 2      Queue *q = queue_create();
 3      bool visited[MAX_V] = {false};
 4      queue_push(q, start);
 5
 6      while (!queue_empty(q)) {
 7          int v = queue_pop(q);
 8          visited[v] = true;
 9          printf("%d ", v);
10
11          for (Node *n = g->adj[v]; n != NULL; n = n->next) {
12              queue_push(q, n->vertex);
13          }
14      }
15  }
```

On a graph containing a cycle, this never terminates. Fix it using the **mark-on-enqueue** approach, where a vertex is marked the moment it is pushed. Select **every** statement that correctly describes that fix.
