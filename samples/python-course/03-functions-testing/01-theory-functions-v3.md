---
id: m03-theory-functions-v3
title: Functions (concepts)
kind: multiple_select
points: 1
tags: [module-03, theory]
choices:
  - text: "A function whose body ends with a bare `return` (no value after it) returns `None`."
    correct: true
  - text: "A variable assigned inside a function does not affect a same-named variable outside it, unless the function declares it `global`."
    correct: true
  - text: "Once a `return` statement executes, no further code in that function call runs - even code inside a loop."
    correct: true
  - text: "`input(...)` and `return ...` do the same thing."
  - text: "Default parameter values are used automatically when the caller omits that argument."
    correct: true
feedback:
  general: "`input` reads a value from the user; `return` hands a value back to the caller - they serve completely different purposes and are not the same. Everything else listed is true."
---

Select **all** statements that are true about Python functions.
