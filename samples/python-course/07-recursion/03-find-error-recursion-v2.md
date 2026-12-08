---
id: m07-find-error-recursion-v2
title: Find the error - missing base case
kind: multiple_select
points: 1
tags: [module-07, debugging]
choices:
  - text: "Line 1"
  - text: "Line 2"
    correct: true
  - text: "Line 3"
  - text: "Line 4"
  - text: "Line 6"
feedback:
  general: "`sum_positive(-3)` never satisfies `n == 0`, so the recursive step keeps calling `sum_positive(-4)`, `sum_positive(-5)`, and so on forever, until Python raises a `RecursionError`. Changing line 2 to `if n <= 0:` gives every negative input (and 0) a base case that returns 0."
---

This program should print `0` (since summing no positive numbers gives 0), but it crashes with a `RecursionError`. Select **every** line that must be changed to fix it.

```
1  def sum_positive(n: int) -> int:
2      if n == 0:
3          return 0
4      return n + sum_positive(n - 1)
5
6  print(sum_positive(-3))
```
