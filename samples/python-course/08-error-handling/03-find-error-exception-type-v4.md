---
id: m08-find-error-exception-type-v4
title: Find the error - wrong exception type (v4)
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
  general: "Line 4 checks whether `row` is positive, so a failed check should raise `ValueError`, not `KeyError`. Because line 10 only catches `ValueError`, the mismatched `KeyError` raised on line 5 is never caught, and the program crashes when `get_seat_row(-2, 40)` is called. Fix line 5 to `raise ValueError(\"row must be positive\")`."
---

This program should catch invalid values and print `Invalid value: ...`, but it crashes instead. Select **every** line that must be changed to fix it.

```
 1  def get_seat_row(row: int, capacity: int) -> str:
 2      if not isinstance(row, int):
 3          raise TypeError("row must be an integer")
 4      if row <= 0:
 5          raise KeyError("row must be positive")
 6      return "front" if row <= capacity // 2 else "back"
 7
 8  try:
 9      print(get_seat_row(-2, 40))
10  except ValueError as ex:
11      print("Invalid value:", ex)
```
