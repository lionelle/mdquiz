---
id: m04-find-error-while-loop-v2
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
  general: "The loop should keep going while `count` is still less than or equal to `limit`, but `while count < limit` stops as soon as `count` reaches `limit` - one iteration too early - so the final value is never added. `sum_up_to(4)` returns `6` (1 + 2 + 3) instead of `10` (1 + 2 + 3 + 4). Changing line 4 to `while count <= limit:` fixes it; every other line is correct."
---

This program should return the sum of every integer from 1 to `limit`, inclusive, but `sum_up_to(4)` returns `6` instead of `10`. Select **every** line that must be changed to fix it.

```
1  def sum_up_to(limit: int) -> int:
2      total = 0
3      count = 1
4      while count < limit:
5          total = total + count
6          count = count + 1
7      return total
```
