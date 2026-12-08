---
id: m12-find-error-binary-search
title: Find the error - binary search bounds
kind: multiple_select
points: 1
tags: [module-12, debugging]
choices:
  - text: "Line 3"
    correct: true
  - text: "Line 5"
  - text: "Line 7"
  - text: "Line 9"
  - text: "Line 11"
feedback:
  general: "`high` starts at `len(items)`, one past the last valid index. As the search narrows, `mid` can land on `len(items)` itself, so `items[mid]` raises an `IndexError`. Line 3 should read `high = len(items) - 1`. Every other line is standard binary search logic: the loop condition, the midpoint calculation, and the low/high updates are all correct."
---

This function should perform binary search over a **sorted** list and return the target's index (or `-1` if it isn't present), but it can crash with an `IndexError`. Select **every** line that must be changed to fix it.

```
1  def binary_search(items: list, target: int) -> int:
2      low = 0
3      high = len(items)
4      while low <= high:
5          mid = (low + high) // 2
6          if items[mid] == target:
7              return mid
8          elif items[mid] < target:
9              low = mid + 1
10         else:
11             high = mid - 1
12     return -1
```
