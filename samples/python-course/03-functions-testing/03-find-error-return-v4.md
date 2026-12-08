---
id: m03-find-error-return-v4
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
  general: "Line 3 prints the value but never returns it, so `half(9)` evaluates to `None`. On line 6, `None * 2` raises a `TypeError`. Change line 3 to `return value`."
---

This program should print `8`, but it crashes. Select **every** line that must be changed to fix it.

```
1  def half(n: int) -> int:
2      value = n // 2
3      print(value)
4
5  outcome = half(9)
6  print(outcome * 2)
```
