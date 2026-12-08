---
id: m07-theory-recursion-v3
title: Recursion (concepts)
kind: multiple_select
points: 1
tags: [module-07, theory]
choices:
  - text: "A recursive function must include a base case: an input for which it returns immediately, with no further recursive call."
    correct: true
  - text: "Each recursive step should bring the input closer to the base case, often by reducing it in some way."
    correct: true
  - text: "A recursive function that never reaches its base case keeps adding frames to the execution stack until Python eventually raises a `RecursionError`."
    correct: true
  - text: "Inside its recursive step, a recursive function may call itself no more than once."
  - text: "A loop always requires more memory than an equivalent recursive function."
feedback:
  general: "A recursive function needs a base case so it can stop, and a recursive step that reduces the problem until that base case is reached. If the base case is never reached, the calls keep piling onto the execution stack until Python raises a RecursionError. Some recursive functions - like one that counts the nodes in a binary tree by calling itself once for each child - call themselves more than once in a single recursive step, so recursion isn't limited to one call per step. Recursion also typically uses *more* memory than an equivalent loop, not less, since every open call keeps its own stack frame alive until it returns."
---

Select **all** statements that are true about recursive functions.
