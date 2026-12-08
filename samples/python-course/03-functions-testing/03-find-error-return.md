---
id: m03-find-error-return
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
  general: "Line 3 prints the result but never returns it, so `square(5)` evaluates to `None`. On line 6, `None + 1` raises a `TypeError`. Change line 3 to `return result`."
---

This program should print `26`, but it crashes. Select **every** line that must be changed to fix it.

```
1  def square(n: int) -> int:
2      result = n * n
3      print(result)
4
5  answer = square(5)
6  print(answer + 1)
```
