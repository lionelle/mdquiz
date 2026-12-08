---
id: m07-find-error-recursion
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
  general: "`factorial(0)` never satisfies `n == 1`, so the recursive step keeps calling `factorial(-1)`, `factorial(-2)`, and so on forever, until Python raises a `RecursionError`. Changing line 2 to `if n <= 1:` gives 0 (and every other non-positive input) a base case that returns 1."
---

This program should print `1` (since 0! is 1 by definition), but it crashes with a `RecursionError`. Select **every** line that must be changed to fix it.

```
1  def factorial(n: int) -> int:
2      if n == 1:
3          return 1
4      return n * factorial(n - 1)
5
6  print(factorial(0))
```
