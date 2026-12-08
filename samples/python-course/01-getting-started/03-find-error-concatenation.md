---
id: m01-find-error-concatenation
title: Find the error - string + int
kind: multiple_select
points: 1
tags: [module-01, debugging]
choices:
  - text: "Line 1"
  - text: "Line 2"
  - text: "Line 3"
  - text: "Line 4"
    correct: true
feedback:
  general: "Line 4 tries to join a string with an int using `+`. Python will not add a `str` and an `int` together. Convert the number first: `print(\"Total minutes: \" + str(total_minutes))`, or use a comma: `print(\"Total minutes:\", total_minutes)`."
---

This program should print the total number of minutes, but it crashes with a `TypeError`. Select **every** line that must be changed to fix it.

```
1  hours = 3
2  minutes = 45
3  total_minutes = hours * 60 + minutes
4  print("Total minutes: " + total_minutes)
```
