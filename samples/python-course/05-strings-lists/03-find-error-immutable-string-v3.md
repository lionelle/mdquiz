---
id: m05-find-error-immutable-string-v3
title: Find the error - modifying a string - v3
kind: multiple_select
points: 1
tags: [module-05, debugging]
choices:
  - text: "Line 1"
  - text: "Line 2"
  - text: "Line 3"
    correct: true
  - text: "Line 4"
  - text: "Line 6"
  - text: "Line 7"
feedback:
  general: "Strings are immutable, so `word[0] = \"*\"` on line 3 raises a `TypeError` - you cannot assign into a string by index. Line 3 must build a new string instead, e.g. `word = \"*\" + word[1:]`."
---

This program should print `*ecret`, but it crashes. Select **every** line that must be changed to fix it.

```
1  def hide_first(word: str) -> str:
2      word = word.lower()
3      word[0] = "*"
4      return word
5
6  result = hide_first("SECRET")
7  print(result)
```
