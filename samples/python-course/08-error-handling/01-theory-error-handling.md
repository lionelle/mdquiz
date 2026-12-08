---
id: m08-theory-error-handling
title: Error handling (concepts)
kind: multiple_select
points: 1
tags: [module-08, theory]
choices:
  - text: "Defensive programming makes code more robust, in part by documenting the assumptions made about parameter values."
    correct: true
  - text: "A function can be called in ways that the person who wrote it did not anticipate."
    correct: true
  - text: "If a function is called incorrectly, it is fine to let it run and produce whatever result comes out."
  - text: "When raising an error, it is best to raise a specific exception type along with a descriptive message."
    correct: true
  - text: "Printing a message to the screen is an acceptable substitute for raising an error."
feedback:
  general: "Defensive programming assumes a function may be misused, so it is not okay to let it misbehave silently - raise a specific, descriptive error instead. Printing to the screen is not a safe substitute because it assumes a console is available, which is often not the case."
---

Select **all** statements that are true about defensive programming and error handling in Python.
