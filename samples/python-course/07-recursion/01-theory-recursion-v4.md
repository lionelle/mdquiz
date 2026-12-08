---
id: m07-theory-recursion-v4
title: Recursion (concepts)
kind: multiple_select
points: 1
tags: [module-07, theory]
choices:
  - text: "Every recursive function requires a base case - some input for which it returns a value without recursing further."
    correct: true
  - text: "The recursive step needs to move the input toward the base case, typically by making the problem smaller with each call."
    correct: true
  - text: "Without a base case that is eventually reached, a recursive function keeps growing the execution stack until Python raises a `RecursionError`."
    correct: true
  - text: "A recursive function is limited to exactly one recursive call within its recursive step."
  - text: "Recursive solutions always use less memory than the equivalent iterative loop."
feedback:
  general: "A recursive function needs a base case so it can stop, and a recursive step that moves the input toward that base case. If the base case is never reached, the calls keep piling onto the execution stack until Python raises a RecursionError. Some recursive functions - like one that lists every subset of a list by calling itself twice per element (once including it, once excluding it) - call themselves more than once in a single recursive step. Recursion also typically uses *more* memory than an equivalent loop, not less, since every open call keeps its own stack frame alive until it returns."
---

Select **all** statements that are true about recursive functions.
