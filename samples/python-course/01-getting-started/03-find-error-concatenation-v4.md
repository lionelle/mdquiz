---
id: m01-find-error-concatenation-v4
title: Find the error - string + int (variation 4)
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
  general: "Line 4 tries to join a string with an int using `+`. Python will not add a `str` and an `int` together. Convert the number first: `print(\"Heat index: \" + str(heat_index))`, or use a comma: `print(\"Heat index:\", heat_index)`."
---

This program should print the heat index, but it crashes with a `TypeError`. Select **every** line that must be changed to fix it.

```
1  temperature = 72
2  humidity = 55
3  heat_index = temperature + humidity
4  print("Heat index: " + heat_index)
```
