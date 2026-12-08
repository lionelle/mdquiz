---
id: m02-find-error-equality-v4
title: Find the error - = vs == v4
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
1  hours = 24
2  if hours == 24:
3      print("full day")
4  elif hours = 8:
5      print("regular")
```
