---
id: m12-find-error-binary-search-v2
title: Find the error - binary search bounds
kind: multiple_select
points: 1
tags: [module-12, debugging]
choices:
  - text: "Line 2"
  - text: "Line 3"
  - text: "Line 4"
    correct: true
  - text: "Line 9"
  - text: "Line 11"
feedback:
  general: "The loop condition `while low < high` stops one iteration too early: once `low` and `high` meet at the single remaining candidate index, the loop should still check it, but `<` exits before that check happens. So a target that sorts to exactly that last remaining position is skipped, and the function wrongly returns -1 even though the target is present. Line 4 should read `while low <= high:`. Every other line is standard binary search logic: `low`/`high` are initialized correctly, the midpoint calculation is correct, and the low/high updates are correct."
---

This function should perform binary search over a **sorted** list and return the target's index (or `-1` if it isn't present), but it can incorrectly return `-1` for a target that **is** present in the list. Select **every** line that must be changed to fix it.

```
1  def binary_search(items: list, target: int) -> int:
2      low = 0
3      high = len(items) - 1
4      while low < high:
5          mid = (low + high) // 2
6          if items[mid] == target:
7              return mid
8          elif items[mid] < target:
9              low = mid + 1
10         else:
11             high = mid - 1
12     return -1
```
