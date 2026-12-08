---
id: m04-theory-while-loops
title: while loops (concepts)
kind: multiple_select
points: 1
tags: [module-04, theory]
choices:
  - text: "A `while` loop's body can execute zero times, if the condition is already false the first time it is checked."
    correct: true
  - text: "The loop condition is checked again before every repetition of the loop body."
    correct: true
  - text: "Something inside the loop body should eventually change the value tested by the loop condition, or the loop may never end."
    correct: true
  - text: "A `while` loop should always be used in place of a function whenever you need to repeat code."
  - text: "A `break` statement can be placed inside a loop body to end the loop early."
    correct: true
feedback:
  general: "A `while` loop can run 0 or more times - the condition is what controls whether the body runs at all, and it is re-checked every time around. The loop body must update something the condition depends on (or use `break`), or the loop never ends. Functions and loops solve different problems: a function lets you call the same code from anywhere, not just from inside a loop, so it does not replace the need for one."
---

Select **all** statements that are true about `while` loops.
