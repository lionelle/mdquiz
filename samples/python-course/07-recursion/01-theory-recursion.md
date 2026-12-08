---
id: m07-theory-recursion
title: Recursion (concepts)
kind: multiple_select
points: 1
tags: [module-07, theory]
choices:
  - text: "Every recursive function must have at least one base case: a condition where it returns a value without calling itself again."
    correct: true
  - text: "The recursive step should move the problem toward the base case, for example by calling the function on a smaller version of the input."
    correct: true
  - text: "If a recursive function never reaches its base case, each call adds another frame to the execution stack until Python raises a `RecursionError`."
    correct: true
  - text: "A recursive function is only allowed to call itself one time inside its recursive step."
  - text: "Recursion always uses less memory than an equivalent loop."
feedback:
  general: "A recursive function needs a base case to stop, and a recursive step that shrinks the problem toward that base case. Skipping the base case (or never reaching it) means the calls never stop, filling the execution stack until Python raises a RecursionError. Some recursive functions (like Fibonacci) call themselves more than once in their recursive step, and recursion typically uses *more* memory than a loop, not less, since every call keeps its own stack frame alive until it returns."
---

Select **all** statements that are true about recursive functions.
