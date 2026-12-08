---
id: m08-match-exceptions
title: Match code to the exception it raises
kind: matching
points: 1
tags: [module-08, code-output]
pairs:
  - left: 'int("five")'
    right: "ValueError"
  - left: "10 // 0"
    right: "ZeroDivisionError"
  - left: '"5" + 3'
    right: "TypeError"
  - left: "[1, 2, 3][5]"
    right: "IndexError"
distractors: ["NameError", "KeyError"]
feedback:
  general: "`int(\"five\")` cannot convert a non-numeric string, raising `ValueError`. `10 // 0` divides by zero, raising `ZeroDivisionError`. `\"5\" + 3` mixes a string and an int with `+`, which Python does not support, raising `TypeError`. `[1, 2, 3][5]` asks for an index beyond the end of the list, raising `IndexError`."
---

Match each expression to the exception it raises when Python evaluates it.
