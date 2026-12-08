---
id: m09-find-error-lookup-v2
title: Find the error - wrong lookup key
kind: multiple_select
points: 1
tags: [module-09, debugging]
choices:
  - text: "Line 1"
  - text: "Line 2"
  - text: "Line 4"
    correct: true
  - text: "Line 5"
  - text: "Line 7"
feedback:
  general: "`basket[amount]` raises a `NameError` because `amount` was never defined. Iterating with `for fruit in basket` walks over the dictionary's keys, so `fruit` is the name to use for the lookup - line 4 should read `basket[fruit]`."
---

This program should print `9`, but it crashes. Select **every** line that must be changed to fix it.

```
1  def total_cost(basket: dict[str, int]) -> int:
2      total = 0
3      for fruit in basket:
4          total = total + basket[amount]
5      return total
6
7  print(total_cost({"apple": 4, "banana": 5}))
```
