---
id: m07-theory-recursion-v2
title: Recursion (concepts)
kind: multiple_select
points: 1
tags: [module-07, theory]
choices:
  - text: "Every recursive function needs at least one base case: a condition where it returns a value directly, without making another recursive call."
    correct: true
  - text: "The recursive step should shrink the problem so each call moves closer to a base case, for example by operating on a smaller piece of the input."
    correct: true
  - text: "If a recursive function's base case is never satisfied, every call adds another frame to the execution stack, and eventually Python raises a `RecursionError`."
    correct: true
  - text: "A recursive function's recursive step is only allowed to make a single recursive call."
  - text: "An equivalent loop always uses more memory than a recursive function."
feedback:
  general: "A recursive function needs a base case so it can stop, and a recursive step that shrinks the problem until that base case is reached. If the base case is never reached, the calls keep piling onto the execution stack until Python raises a RecursionError. Some recursive functions - like the Tower of Hanoi solution, which makes two recursive calls in its recursive step - call themselves more than once, so recursion isn't limited to a single call per step. Recursion also typically uses *more* memory than an equivalent loop, not less, since every open call keeps its own stack frame alive until it returns."
---

Select **all** statements that are true about recursive functions.
