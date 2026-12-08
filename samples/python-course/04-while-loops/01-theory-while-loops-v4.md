---
id: m04-theory-while-loops-v4
title: while loops (concepts)
kind: multiple_select
points: 1
tags: [module-04, theory]
choices:
  - text: "A `while` loop repeats its body for as long as its condition evaluates to `True`."
    correct: true
  - text: "Each time through a `while` loop, Python checks the condition again before deciding whether to repeat the body."
    correct: true
  - text: "A `while` loop needs something inside its body to eventually make the condition `False`, or it may never terminate."
    correct: true
  - text: "A `while` loop should never be used when a `for` loop would also work, even if you don't know the exact number of repetitions in advance."
  - text: "Placing a `break` statement inside the loop body lets the program exit the loop early, before the condition becomes `False` on its own."
    correct: true
feedback:
  general: "A `while` loop keeps repeating its body exactly as long as its condition stays `True`, and that condition is re-evaluated before every pass, not just the first. Because of that, something in the body needs to eventually make the condition `False`, or the loop never ends. A `for` loop is a natural fit when the number of repetitions is known ahead of time, but a `while` loop is still the right tool whenever that count isn't known in advance - the two are not interchangeable in every case. A `break` statement lets the program leave the loop immediately, even while the condition is still `True`."
---

Select **all** statements that are true about `while` loops.
