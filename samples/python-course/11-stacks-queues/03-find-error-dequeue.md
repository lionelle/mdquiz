---
id: m11-find-error-dequeue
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
    correct: true
  - text: "Line 17"
feedback:
  general: "`dequeue()` increments `self.start` *before* reading `self.data[self.start]`, so it skips over the front item and returns the second item instead of the first. Lines 12 and 13 must be swapped: read `item = self.data[self.start]` first, *then* do `self.start += 1`, so the front item is captured before the pointer moves past it."
---

This queue should print `10` (the first item enqueued), but it prints `20` instead. Select **every** line that must be changed to fix it.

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
12          self.start += 1
13          item = self.data[self.start]
14          return item
15
16  q = Queue(5)
17  q.enqueue(10)
18  q.enqueue(20)
19  q.enqueue(30)
20  print(q.dequeue())
```
