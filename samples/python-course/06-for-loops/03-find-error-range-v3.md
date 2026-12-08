---
id: m06-find-error-range-v3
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
  general: "`range(1, n)` stops one before `n`, so it produces 1 through 7 and never includes 8 itself - the sum comes out to 28 (1 + 2 + ... + 7) instead of 36 (1 + 2 + ... + 8). Changing line 3 to `range(1, n + 1)` includes `n` in the sequence; every other line is correct."
---

This program should return the sum of every integer from 1 to `n`, inclusive, but `sum_to_eight(8)` returns `28` instead of `36`. Select **every** line that must be changed to fix it.

```
1  def sum_to_eight(n: int) -> int:
2      total = 0
3      for i in range(1, n):
4          total = total + i
5      return total
6
7  print(sum_to_eight(8))
```
