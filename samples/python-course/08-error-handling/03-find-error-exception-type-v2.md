---
id: m08-find-error-exception-type-v2
title: Find the error - wrong exception type (v2)
kind: multiple_select
points: 1
tags: [module-08, debugging]
choices:
  - text: "Line 1"
  - text: "Line 3"
  - text: "Line 5"
    correct: true
  - text: "Line 9"
  - text: "Line 10"
feedback:
  general: "Line 4 checks whether `count` is positive, so a failed check should raise `ValueError`, not `TypeError`. Because line 10 only catches `ValueError`, the mismatched `TypeError` raised on line 5 is never caught, and the program crashes when `get_average(10, 0)` is called. Fix line 5 to `raise ValueError(\"count must be positive\")`."
---

This program should catch invalid values and print `Invalid value: ...`, but it crashes instead. Select **every** line that must be changed to fix it.

```
 1  def get_average(total: int, count: int) -> float:
 2      if not isinstance(count, int):
 3          raise TypeError("count must be an integer")
 4      if count <= 0:
 5          raise TypeError("count must be positive")
 6      return total / count
 7
 8  try:
 9      print(get_average(10, 0))
10  except ValueError as ex:
11      print("Invalid value:", ex)
```
