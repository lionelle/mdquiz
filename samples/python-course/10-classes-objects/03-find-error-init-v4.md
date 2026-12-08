---
id: m10-find-error-init-v4
title: Find the error - missing self
kind: multiple_select
points: 1
tags: [module-10, debugging]
choices:
  - text: "Line 2"
  - text: "Line 3"
  - text: "Line 4"
    correct: true
  - text: "Line 6"
  - text: "Line 7"
feedback:
  general: "Line 4 assigns to the local parameter `score` instead of the object's attribute, so `self.score` is never created. Line 7 then crashes trying to read `self.score`, which does not exist. Changing line 4 to `self.score = score` fixes it."
---

This program should print `15`, but it crashes when run. Select **every** line that must be changed to fix it.

```
1  class Player:
2      def __init__(self, name: str, score: int) -> None:
3          self.name = name
4          score = score
5
6      def add_point(self, pts: int) -> None:
7          self.score += pts
8
9  zoe = Player("Zoe", 10)
10 zoe.add_point(5)
11 print(zoe.score)
```
