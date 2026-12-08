---
id: m04-theory-while-loops-v3
title: while loops (concepts)
kind: multiple_select
points: 1
tags: [module-04, theory]
choices:
  - text: "A `while` loop's condition is evaluated before the loop begins, and then never checked again until the whole loop naturally finishes."
  - text: "It's possible for a `while` loop to skip its body entirely, if the condition is already `False` on the first check."
    correct: true
  - text: "A `while` loop re-checks its condition before every single pass through the body, not only the first one."
    correct: true
  - text: "Forgetting to update the variable a `while` loop's condition depends on can cause the loop to run forever."
    correct: true
  - text: "A `break` statement immediately exits the enclosing loop, even if the loop's condition is still `True`."
    correct: true
feedback:
  general: "The condition of a `while` loop is re-checked before *every* pass through the body, not just once at the start - it is never a one-time check that holds until the loop finishes. Because the condition is checked up front each time, the body can be skipped altogether if it starts out `False`. Since the loop only keeps going while the condition stays true, forgetting to update whatever the condition depends on can leave it running forever. A `break` cuts the loop short immediately, regardless of what the condition would otherwise evaluate to."
---

Select **all** statements that are true about `while` loops.
