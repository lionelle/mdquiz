---
id: m06-theory-for-loops-v2
title: for loops (concepts)
kind: multiple_select
points: 1
tags: [module-06, theory]
choices:
  - text: "`range(n)` produces values starting at 0, up to but not including `n`."
    correct: true
  - text: "After `for i in range(8): ...` finishes running, `i` still exists and equals 7."
    correct: true
  - text: "`range(12, 3, -1)` includes both 12 and 3 in its sequence."
  - text: "Any `for` loop can be rewritten as an equivalent `while` loop."
    correct: true
  - text: "Any `while` loop can be rewritten as an equivalent `for` loop."
  - text: "A `for` loop can iterate directly over the elements of a list, without needing `range()`."
    correct: true
feedback:
  general: "`range(n)` always stops one short of `n`, and a loop's variable keeps its final value after the loop ends rather than disappearing - so `range(12, 3, -1)` stops at 4 and never reaches 3 (you would need `range(12, 2, -1)` to include 3). Every `for` loop can be rewritten as a `while` loop, but not every `while` loop can be rewritten as a `for` loop - a loop that keeps asking for input until it is valid has no fixed count of repetitions to hand to `range()`. A `for` loop can also iterate directly over a list's elements with no `range()` at all."
---

Select **all** statements that are true about `for` loops.
