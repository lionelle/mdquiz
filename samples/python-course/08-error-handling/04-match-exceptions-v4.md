---
id: m08-match-exceptions-v4
title: Match code to the exception it raises (v4)
kind: matching
points: 1
tags: [module-08, code-output]
pairs:
  - left: 'int("3,000")'
    right: "ValueError"
  - left: "100 % 0"
    right: "ZeroDivisionError"
  - left: "len(5)"
    right: "TypeError"
  - left: '"abcde"[10]'
    right: "IndexError"
distractors: ["KeyError", "ImportError"]
feedback:
  general: "`int(\"3,000\")` cannot parse a string containing a comma as an integer, raising `ValueError`. `100 % 0` divides by zero, raising `ZeroDivisionError`. `len(5)` asks for the length of an `int`, which has none, raising `TypeError`. `\"abcde\"[10]` asks for an index beyond the end of the string, raising `IndexError`."
---

Match each expression to the exception it raises when Python evaluates it.
