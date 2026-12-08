---
id: m05-find-error-immutable-string-v2
title: Find the error - modifying a string - v2
kind: multiple_select
points: 1
tags: [module-05, debugging]
choices:
  - text: "Line 1"
  - text: "Line 2"
    correct: true
  - text: "Line 3"
  - text: "Line 5"
  - text: "Line 6"
feedback:
  general: "Strings are immutable, so `word[-1] = \"!\"` on line 2 raises a `TypeError` - you cannot assign into a string by index. Line 2 must build a new string instead, e.g. `word = word[:-1] + \"!\"`."
---

This program should print `he!`, but it crashes. Select **every** line that must be changed to fix it.

```
1  def yell(word: str) -> str:
2      word[-1] = "!"
3      return word
4
5  result = yell("hey")
6  print(result)
```
