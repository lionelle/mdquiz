---
id: m08-theory-error-handling-v2
title: Error handling (concepts) (v2)
kind: multiple_select
points: 1
tags: [module-08, theory]
choices:
  - text: "Asking permission means checking a condition before running risky code and raising an error if that condition fails."
    correct: true
  - text: "Asking forgiveness means attempting the risky code directly and handling the error afterward with try/except, if one occurs."
    correct: true
  - text: "Once a function documents its assumptions in a docstring, it no longer needs to validate its parameters at runtime."
  - text: "A function should defend against every conceivable misuse, even ones that are effectively impossible to trigger in practice."
  - text: "Both asking permission and asking forgiveness are legitimate ways to defend a function against invalid input."
    correct: true
feedback:
  general: "Asking permission means checking a condition first and raising an error before anything goes wrong; asking forgiveness means attempting the operation and handling the error with try/except if it occurs. A docstring documents assumptions but does not enforce them, so runtime validation is still needed. Defensive programming targets realistic misuse, not every conceivable one - both permission and forgiveness are valid strategies for the misuse that matters."
---

Select **all** statements that are true about defensive programming and error handling in Python.
