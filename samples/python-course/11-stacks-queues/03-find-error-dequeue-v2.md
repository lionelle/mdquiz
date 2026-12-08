---
id: m11-find-error-dequeue-v2
title: Find the error - dequeue order
kind: multiple_select
points: 1
tags: [module-11, debugging]
choices:
  - text: "Line 3"
  - text: "Line 8"
    correct: true
  - text: "Line 9"
    correct: true
  - text: "Line 13"
  - text: "Line 17"
feedback:
  general: "`enqueue()` increments `self.end` *before* writing to `self.data[self.end]`, so slot `0` is never used and every item lands one slot too far over. Lines 8 and 9 must be swapped: write `self.data[self.end] = item` first, *then* do `self.end += 1`, so each item is stored at the current rear before the pointer advances."
---

This queue should print `10` (the first item enqueued), but it prints `0` instead. Select **every** line that must be changed to fix it.

```
 1  class Queue:
 2      def __init__(self, size: int) -> None:
 3          self.data = [0] * size
 4          self.start = 0
 5          self.end = 0
 6
 7      def enqueue(self, item: int) -> None:
 8          self.end += 1
 9          self.data[self.end] = item
10
11      def dequeue(self) -> int:
12          item = self.data[self.start]
13          self.start += 1
14          return item
15
16  q = Queue(5)
17  q.enqueue(10)
18  q.enqueue(20)
19  q.enqueue(30)
20  print(q.dequeue())
```
