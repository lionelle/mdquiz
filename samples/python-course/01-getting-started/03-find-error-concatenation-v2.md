---
id: m01-find-error-concatenation-v2
title: Find the error - string + int (variation 2)
kind: multiple_select
points: 1
tags: [module-01, debugging]
choices:
  - text: "Line 1"
  - text: "Line 2"
  - text: "Line 3"
    correct: true
  - text: "Line 4"
feedback:
  general: "Line 3 tries to join a string with an int using `+`. Python will not add a `str` and an `int` together. Convert the number first: `print(\"Total apples: \" + str(apples))`, or use a comma: `print(\"Total apples:\", apples)`."
---

This program should print the number of apples, but it crashes with a `TypeError`. Select **every** line that must be changed to fix it.

```
1  apples = 5
2  price_per_apple = 2
3  print("Total apples: " + apples)
4  total_cost = apples * price_per_apple
```
