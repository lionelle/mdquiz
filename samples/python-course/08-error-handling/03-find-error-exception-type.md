---
id: m08-find-error-exception-type
title: Find the error - wrong exception type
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
  general: "Line 2 checks whether `people` is an integer, so a failed check should raise `TypeError`, not `ValueError`. Because line 10 only catches `TypeError`, the mismatched `ValueError` raised on line 3 is never caught, and the program crashes when `get_shares(10, \"3\")` is called. Fix line 3 to `raise TypeError(\"people must be an integer\")`."
---

This program should catch invalid types and print `Invalid type: ...`, but it crashes instead. Select **every** line that must be changed to fix it.

```
 1  def get_shares(total: int, people: int) -> int:
 2      if not isinstance(people, int):
 3          raise ValueError("people must be an integer")
 4      if people <= 0:
 5          raise ValueError("people must be positive")
 6      return total // people
 7
 8  try:
 9      print(get_shares(10, "3"))
10  except TypeError as ex:
11      print("Invalid type:", ex)
```
