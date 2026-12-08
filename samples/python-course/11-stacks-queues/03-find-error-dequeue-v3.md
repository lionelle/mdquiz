---
id: m11-find-error-dequeue-v3
title: Find the error - dequeue order
kind: multiple_select
points: 1
tags: [module-11, debugging]
choices:
  - text: "Line 3"
  - text: "Line 8"
  - text: "Line 12"
    correct: true
  - text: "Line 13"
  - text: "Line 19"
feedback:
  general: "`dequeue()` reads `self.data[self.end]` instead of `self.data[self.start]`, so it returns whatever sits at the rear pointer instead of the front item. Only line 12 needs to change: read `item = self.data[self.start]` so the front item is the one returned. `enqueue()` and the increment of `self.start` on line 13 are already correct."
---

This queue should print `5` (the first item enqueued), but it prints `0` instead. Select **every** line that must be changed to fix it.

```
 1  class Queue:
 2      def __init__(self, size: int) -> None:
 3          self.data = [0] * size
 4          self.start = 0
 5          self.end = 0
 6
 7      def enqueue(self, item: int) -> None:
 8          self.data[self.end] = item
 9          self.end += 1
10
11      def dequeue(self) -> int:
12          item = self.data[self.end]
13          self.start += 1
14          return item
15
16  q = Queue(5)
17  q.enqueue(5)
18  q.enqueue(15)
19  q.enqueue(25)
20  print(q.dequeue())
```
