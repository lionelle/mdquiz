---
id: m02-find-error-equality-v3
title: Find the error - = vs == v3
kind: multiple_select
points: 1
tags: [module-02, debugging]
choices:
  - text: 'Line 2'
  - text: 'Line 3'
  - text: 'Line 4'
    correct: true
  - text: 'Line 5'
feedback:
  general: 'Line 4 uses `=` (assignment) inside a condition, which is a SyntaxError. A condition must compare with `==` - notice line 2 already does this correctly.'
---

This program should run, but it crashes with a `SyntaxError`. Select **every** line that must be changed to fix it.

```
1  count = 20
2  if count == 20:
3      print("high")
4  elif count = 12:
5      print("low")
```
