---
id: m02-find-error-equality
title: Find the error - = vs ==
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
1  answer = 7
2  if answer == 7:
3      print("correct")
4  elif answer = 3:
5      print("close")
```
