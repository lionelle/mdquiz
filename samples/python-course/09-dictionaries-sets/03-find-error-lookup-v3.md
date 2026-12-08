---
id: m09-find-error-lookup-v3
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
  general: "`items[label]` raises a `NameError` because `label` was never defined. Iterating with `for thing in items` walks over the dictionary's keys, so `thing` is the name to use for the lookup - line 4 should read `items[thing]`."
---

This program should print `10`, but it crashes. Select **every** line that must be changed to fix it.

```
1  def total_weight(items: dict[str, int]) -> int:
2      total = 0
3      for thing in items:
4          total = total + items[label]
5      return total
6
7  print(total_weight({"box": 3, "crate": 7}))
```
