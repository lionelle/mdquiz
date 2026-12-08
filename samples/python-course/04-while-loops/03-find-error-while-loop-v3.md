---
id: m04-find-error-while-loop-v3
title: Find the error - loop condition
kind: multiple_select
points: 1
tags: [module-04, debugging]
choices:
  - text: "Line 2"
  - text: "Line 3"
  - text: "Line 4"
    correct: true
  - text: "Line 5"
  - text: "Line 6"
feedback:
  general: "The loop should keep going while `count` is still greater than or equal to 1, but `while count > 1` stops as soon as `count` reaches `1` - one iteration too early - so the smallest value is never added. `sum_down_to_one(3)` returns `5` (3 + 2) instead of `6` (3 + 2 + 1). Changing line 4 to `while count > 0:` fixes it; every other line is correct."
---

This program should return the sum of every integer from `limit` down to 1, inclusive, but `sum_down_to_one(3)` returns `5` instead of `6`. Select **every** line that must be changed to fix it.

```
1  def sum_down_to_one(limit: int) -> int:
2      total = 0
3      count = limit
4      while count > 1:
5          total = total + count
6          count = count - 1
7      return total
```
