---
id: m03-find-error-return-v3
title: Find the error - print vs return
kind: multiple_select
points: 1
tags: [module-03, debugging]
choices:
  - text: "Line 1"
  - text: "Line 2"
  - text: "Line 3"
    correct: true
  - text: "Line 5"
  - text: "Line 6"
feedback:
  general: "Line 3 prints the value but never returns it, so `double(7)` evaluates to `None`. On line 6, `None - 3` raises a `TypeError`. Change line 3 to `return value`."
---

This program should print `11`, but it crashes. Select **every** line that must be changed to fix it.

```
1  def double(n: int) -> int:
2      value = n * 2
3      print(value)
4
5  result = double(7)
6  print(result - 3)
```
