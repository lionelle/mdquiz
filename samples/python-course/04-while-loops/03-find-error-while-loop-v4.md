---
id: m04-find-error-while-loop-v4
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
  general: "The loop should keep going only while `count` is still less than or equal to `limit`, but `while count <= limit + 1` lets the loop run one iteration too many, multiplying in an extra factor of `limit + 1`. `product_up_to(4)` returns `120` (1 x 2 x 3 x 4 x 5) instead of `24` (1 x 2 x 3 x 4). Changing line 4 to `while count <= limit:` fixes it; every other line is correct."
---

This program should return the product of every integer from 1 to `limit`, inclusive, but `product_up_to(4)` returns `120` instead of `24`. Select **every** line that must be changed to fix it.

```
1  def product_up_to(limit: int) -> int:
2      total = 1
3      count = 1
4      while count <= limit + 1:
5          total = total * count
6          count = count + 1
7      return total
```
