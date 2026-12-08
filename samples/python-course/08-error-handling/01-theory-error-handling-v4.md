---
id: m08-theory-error-handling-v4
title: Error handling (concepts) (v4)
kind: multiple_select
points: 1
tags: [module-08, theory]
choices:
  - text: "Raising `Exception` with no further detail is just as helpful to a caller as raising a specific exception type like `ValueError`."
  - text: "If a function detects an invalid argument, printing a warning and returning a default value is an acceptable alternative to raising an error."
  - text: "Programming defensively means anticipating that a function might be called with unexpected arguments, even by careful callers."
    correct: true
  - text: "A well-written error message benefits whoever calls the function, whether that is a teammate or the original author months later."
    correct: true
  - text: "Raising an error as soon as an invalid argument is detected is better than letting the mistake propagate deeper into the program."
    correct: true
feedback:
  general: "A generic `Exception` tells the caller nothing about what went wrong, while a specific type like `ValueError` does; printing a warning and returning a default silently hides the mistake instead of reporting it. Defensive programming assumes any caller, however careful, might pass unexpected arguments, so raising the error as soon as it is detected - with a message useful to any future reader - stops the mistake before it spreads."
---

Select **all** statements that are true about defensive programming and error handling in Python.
