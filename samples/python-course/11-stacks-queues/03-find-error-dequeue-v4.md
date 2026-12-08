---
id: m11-find-error-dequeue-v4
title: Find the error - dequeue order
kind: multiple_select
points: 1
tags: [module-11, debugging]
choices:
  - text: "Line 3"
  - text: "Line 8"
    correct: true
  - text: "Line 9"
  - text: "Line 12"
  - text: "Line 17"
feedback:
  general: "`enqueue()` writes to `self.data[self.start]` instead of `self.data[self.end]`, so every call overwrites the same slot instead of adding to the rear — later items silently clobber earlier ones. Only line 8 needs to change: write `self.data[self.end] = item` so each new item lands at the current rear. `dequeue()` is already correct."
---

This queue should print `7` (the first item enqueued), but it prints `21` instead. Select **every** line that must be changed to fix it.

```
 1  class Queue:
 2      def __init__(self, size: int) -> None:
 3          self.data = [0] * size
 4          self.start = 0
 5          self.end = 0
 6
 7      def enqueue(self, item: int) -> None:
 8          self.data[self.start] = item
 9          self.end += 1
10
11      def dequeue(self) -> int:
12          item = self.data[self.start]
13          self.start += 1
14          return item
15
16  q = Queue(5)
17  q.enqueue(7)
18  q.enqueue(14)
19  q.enqueue(21)
20  print(q.dequeue())
```
