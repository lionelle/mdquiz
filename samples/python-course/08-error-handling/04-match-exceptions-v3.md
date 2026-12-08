---
id: m08-match-exceptions-v3
title: Match code to the exception it raises (v3)
kind: matching
points: 1
tags: [module-08, code-output]
pairs:
  - left: 'int("3.14")'
    right: "ValueError"
  - left: "7 // 0"
    right: "ZeroDivisionError"
  - left: '[1, 2] + "a"'
    right: "TypeError"
  - left: "(1, 2, 3)[9]"
    right: "IndexError"
distractors: ["AttributeError", "StopIteration"]
feedback:
  general: "`int(\"3.14\")` cannot parse a decimal string as an integer, raising `ValueError`. `7 // 0` divides by zero, raising `ZeroDivisionError`. `[1, 2] + \"a\"` mixes a list and a string with `+`, which Python does not support, raising `TypeError`. `(1, 2, 3)[9]` asks for an index beyond the end of the tuple, raising `IndexError`."
---

Match each expression to the exception it raises when Python evaluates it.
