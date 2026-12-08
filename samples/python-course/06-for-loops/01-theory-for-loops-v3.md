---
id: m06-theory-for-loops-v3
title: for loops (concepts)
kind: multiple_select
points: 1
tags: [module-06, theory]
choices:
  - text: "`range(n)` produces values starting at 0, up to but not including `n`."
    correct: true
  - text: "After `for i in range(15): ...` finishes running, `i` still exists and equals 14."
    correct: true
  - text: "`range(9, 2, -2)` includes both 9 and 2 in its sequence."
  - text: "Any `for` loop can be rewritten as an equivalent `while` loop."
    correct: true
  - text: "Any `while` loop can be rewritten as an equivalent `for` loop."
  - text: "A `for` loop can iterate directly over the items of a tuple, without needing `range()`."
    correct: true
feedback:
  general: "`range(n)` always stops one short of `n`, and a loop's variable keeps its final value after the loop ends rather than disappearing - so `range(9, 2, -2)` stops at 3 and never reaches 2 (the step of -2 from 9 lands on 7, 5, 3, then stops before 1). Every `for` loop can be rewritten as a `while` loop, but not every `while` loop can be rewritten as a `for` loop - a loop that keeps asking for input until it is valid has no fixed count of repetitions to hand to `range()`. A `for` loop can also iterate directly over a tuple's items with no `range()` at all."
---

Select **all** statements that are true about `for` loops.
