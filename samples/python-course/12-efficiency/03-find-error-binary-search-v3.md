---
id: m12-find-error-binary-search-v3
title: Find the error - binary search bounds
kind: multiple_select
points: 1
tags: [module-12, debugging]
choices:
  - text: "Line 2"
    correct: true
  - text: "Line 4"
  - text: "Line 5"
  - text: "Line 8"
  - text: "Line 11"
feedback:
  general: "`low` starts at `1` instead of `0`, so index `0` is never examined by the loop. If the target happens to be the smallest element in the list (the one at index `0`), the function will never check it and will incorrectly return `-1` even though the target is present. Line 2 should read `low = 0`. Every other line is standard binary search logic: `high` is initialized correctly, the loop condition and midpoint calculation are correct, and the low/high updates are correct."
---

This function should perform binary search over a **sorted** list and return the target's index (or `-1` if it isn't present), but it can incorrectly return `-1` for a target that **is** present in the list - specifically, the smallest element. Select **every** line that must be changed to fix it.

```
1  def binary_search(items: list, target: int) -> int:
2      low = 1
3      high = len(items) - 1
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
