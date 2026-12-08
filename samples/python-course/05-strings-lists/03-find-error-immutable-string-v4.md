---
id: m05-find-error-immutable-string-v4
title: Find the error - modifying a string - v4
kind: multiple_select
points: 1
tags: [module-05, debugging]
choices:
  - text: "Line 1"
  - text: "Line 2"
  - text: "Line 3"
  - text: "Line 4"
    correct: true
  - text: "Line 5"
  - text: "Line 7"
  - text: "Line 8"
feedback:
  general: "Strings are immutable, so `text[middle] = \"*\"` on line 4 raises a `TypeError` - you cannot assign into a string by index. Line 4 must build a new string instead, e.g. `text = text[:middle] + \"*\" + text[middle + 1:]`."
---

This program should print `ap*le`, but it crashes. Select **every** line that must be changed to fix it.

```
1  def replace_middle(text: str) -> str:
2      text = text.strip()
3      middle = len(text) // 2
4      text[middle] = "*"
5      return text
6
7  result = replace_middle(" apple ")
8  print(result)
```
