---
id: m02-find-error-equality-v2
title: Find the error - = vs == v2
kind: multiple_select
points: 1
tags: [module-02, debugging]
choices:
  - text: 'Line 2'
    correct: true
  - text: 'Line 3'
  - text: 'Line 4'
  - text: 'Line 5'
feedback:
  general: 'Line 2 uses `=` (assignment) inside a condition, which is a SyntaxError. A condition must compare with `==` - notice line 4 already does this correctly.'
---

This program should run, but it crashes with a `SyntaxError`. Select **every** line that must be changed to fix it.

```
1  temp = 98
2  if temp = 100:
3      print("boiling")
4  elif temp == 0:
5      print("freezing")
```
