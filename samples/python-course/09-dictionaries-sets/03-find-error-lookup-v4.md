---
id: m09-find-error-lookup-v4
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
  general: "`scores[name]` raises a `NameError` because `name` was never defined. Iterating with `for player in scores` walks over the dictionary's keys, so `player` is the name to use for the lookup - line 4 should read `scores[player]`."
---

This program should print `13`, but it crashes. Select **every** line that must be changed to fix it.

```
1  def total_points(scores: dict[str, int]) -> int:
2      total = 0
3      for player in scores:
4          total = total + scores[name]
5      return total
6
7  print(total_points({"ann": 6, "bo": 2, "cy": 5}))
```
