---
id: m12-find-error-binary-search-v4
title: Find the error - binary search bounds
kind: multiple_select
points: 1
tags: [module-12, debugging]
choices:
  - text: "Line 3"
  - text: "Line 4"
  - text: "Line 6"
  - text: "Line 8"
    correct: true
  - text: "Line 11"
feedback:
  general: "The `elif` condition is backwards: when `items[mid]` is greater than `target`, the search should look in the **left** half (`high = mid - 1`), but this code instead moves `low` up and searches the **right** half. That sends the search in the wrong direction for almost every target, so the function ends up incorrectly returning `-1` for targets that are actually present (it only happens to work when the very first `mid` checked is an exact match). Line 8 should read `elif items[mid] < target:`. Every other line is standard binary search logic: `low`/`high` are initialized correctly, the loop condition and midpoint calculation are correct, and the `else` branch is correct."
---

This function should perform binary search over a **sorted** list and return the target's index (or `-1` if it isn't present), but it can incorrectly return `-1` for most targets that **are** present in the list. Select **every** line that must be changed to fix it.

```
1  def binary_search(items: list, target: int) -> int:
2      low = 0
3      high = len(items) - 1
4      while low <= high:
5          mid = (low + high) // 2
6          if items[mid] == target:
7              return mid
8          elif items[mid] > target:
9              low = mid + 1
10         else:
11             high = mid - 1
12     return -1
```
