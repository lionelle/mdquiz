---
id: m06-find-error-range
title: Find the error - loop range
kind: multiple_select
points: 1
tags: [module-06, debugging]
choices:
  - text: "Line 1"
  - text: "Line 2"
  - text: "Line 3"
    correct: true
  - text: "Line 4"
  - text: "Line 7"
feedback:
  general: "`range(1, n)` stops one before `n`, so it produces 1 through 9 and never includes 10 itself - the sum comes out to 45 (1 + 2 + ... + 9) instead of 55 (1 + 2 + ... + 10). Changing line 3 to `range(1, n + 1)` includes `n` in the sequence; every other line is correct."
---

This program should return the sum of every integer from 1 to `n`, inclusive, but `sum_to_ten(10)` returns `45` instead of `55`. Select **every** line that must be changed to fix it.

```
1  def sum_to_ten(n: int) -> int:
2      total = 0
3      for i in range(1, n):
4          total = total + i
5      return total
6
7  print(sum_to_ten(10))
```
