---
id: m08-find-error-exception-type-v3
title: Find the error - wrong exception type (v3)
kind: multiple_select
points: 1
tags: [module-08, debugging]
choices:
  - text: "Line 1"
  - text: "Line 3"
    correct: true
  - text: "Line 5"
  - text: "Line 9"
  - text: "Line 10"
feedback:
  general: "Line 2 checks whether `months` is an integer, so a failed check should raise `TypeError`, not `IndexError`. Because line 10 only catches `TypeError`, the mismatched `IndexError` raised on line 3 is never caught, and the program crashes when `get_installments(120, \"6\")` is called. Fix line 3 to `raise TypeError(\"months must be an integer\")`."
---

This program should catch invalid types and print `Invalid type: ...`, but it crashes instead. Select **every** line that must be changed to fix it.

```
 1  def get_installments(total: int, months: int) -> int:
 2      if not isinstance(months, int):
 3          raise IndexError("months must be an integer")
 4      if months <= 0:
 5          raise ValueError("months must be positive")
 6      return -(-total // months)
 7
 8  try:
 9      print(get_installments(120, "6"))
10  except TypeError as ex:
11      print("Invalid type:", ex)
```
