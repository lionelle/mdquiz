---
id: m04-theory-while-loops-v2
title: while loops (concepts)
kind: multiple_select
points: 1
tags: [module-04, theory]
choices:
  - text: "A `while` loop's body may run zero times, if the condition is already `False` the first time it's checked."
    correct: true
  - text: "Python re-checks a `while` loop's condition before every pass through the body, including the very first one."
    correct: true
  - text: "A `continue` statement inside a loop body skips the rest of that pass and jumps straight to re-checking the condition."
    correct: true
  - text: "A `while` loop always executes its body at least once before the condition is ever checked."
  - text: "If nothing inside the loop body ever changes the value the condition depends on, the loop may run forever."
    correct: true
feedback:
  general: "A `while` loop only checks its condition *before* running the body, so it can run 0 or more times - there is no guaranteed first run. That condition is re-checked before every single pass, not just the first. A `continue` statement ends the current pass early and jumps back to the condition check, while the loop as a whole keeps going. Because the loop depends on its condition changing, forgetting to update whatever the condition tests can leave it running forever."
---

Select **all** statements that are true about `while` loops.
