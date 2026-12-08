---
id: m08-match-exceptions-v2
title: Match code to the exception it raises (v2)
kind: matching
points: 1
tags: [module-08, code-output]
pairs:
  - left: 'float("xyz")'
    right: "ValueError"
  - left: "5 % 0"
    right: "ZeroDivisionError"
  - left: '"3" * "2"'
    right: "TypeError"
  - left: '"hello"[10]'
    right: "IndexError"
distractors: ["NameError", "KeyError"]
feedback:
  general: "`float(\"xyz\")` cannot convert a non-numeric string, raising `ValueError`. `5 % 0` divides by zero, raising `ZeroDivisionError`. `\"3\" * \"2\"` multiplies a string by another string, which Python does not support, raising `TypeError`. `\"hello\"[10]` asks for an index beyond the end of the string, raising `IndexError`."
---

Match each expression to the exception it raises when Python evaluates it.
