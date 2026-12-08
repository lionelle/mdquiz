---
id: m08-theory-error-handling-v3
title: Error handling (concepts) (v3)
kind: multiple_select
points: 1
tags: [module-08, theory]
choices:
  - text: "A defensive function should validate both the type and the value of its parameters, since either one might be wrong."
    correct: true
  - text: "It is acceptable for a function to silently return `None` when it receives an invalid argument, instead of raising an error."
  - text: "A raised exception's message should explain what was expected and what was actually received, without requiring the caller to read the function's source code."
    correct: true
  - text: "Because Python does not enforce type hints at runtime, a parameter can still be passed a value of the wrong type even when the function signature says otherwise."
    correct: true
  - text: "Defensive programming is only necessary for functions that will be called by other people, never for code you call yourself."
feedback:
  general: "A parameter can be the wrong type or an invalid value, so both should be checked. Returning `None` instead of raising hides the problem rather than reporting it, while a good error message tells the caller what was expected and what was received without them needing to read the implementation. Type hints in Python are not enforced at runtime, so a caller can still pass the wrong type; defensive programming protects any caller, including your own future code."
---

Select **all** statements that are true about defensive programming and error handling in Python.
