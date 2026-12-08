---
id: m05-find-error-immutable-string
title: Find the error - modifying a string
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
  general: "Strings are immutable, so `name[0] = ...` on line 2 raises a `TypeError` - you cannot assign into a string by index. Line 2 must build a new string instead, e.g. `name = name[0].upper() + name[1:]`."
---

This program should print `Alice`, but it crashes. Select **every** line that must be changed to fix it.

```
1  def capitalize_name(name: str) -> str:
2      name[0] = name[0].upper()
3      return name
4
5  result = capitalize_name("alice")
6  print(result)
```
