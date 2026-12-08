---
id: m01-find-error-concatenation-v3
title: Find the error - string + int (variation 3)
kind: multiple_select
points: 1
tags: [module-01, debugging]
choices:
  - text: "Line 1"
  - text: "Line 2"
    correct: true
  - text: "Line 3"
  - text: "Line 4"
feedback:
  general: "Line 2 tries to join a string with an int using `+`. Python will not add a `str` and an `int` together. Convert the number first: `message = \"Score: \" + str(score)`, or build the string with an f-string: `message = f\"Score: {score}\"`."
---

This program should build a score message, but it crashes with a `TypeError`. Select **every** line that must be changed to fix it.

```
1  score = 90
2  message = "Score: " + score
3  bonus = score + 10
4  print(message, bonus)
```
