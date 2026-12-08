---
id: m06-theory-for-loops-v4
title: for loops (concepts)
kind: multiple_select
points: 1
tags: [module-06, theory]
choices:
  - text: "`range(n)` produces values starting at 0, up to but not including `n`."
    correct: true
  - text: "After `for i in range(6): ...` finishes running, `i` still exists and equals 5."
    correct: true
  - text: "`range(20, 5, -5)` includes both 20 and 5 in its sequence."
  - text: "Any `for` loop can be rewritten as an equivalent `while` loop."
    correct: true
  - text: "Any `while` loop can be rewritten as an equivalent `for` loop."
  - text: "A `for` loop can iterate directly over the characters of a string, without needing `range()`."
    correct: true
feedback:
  general: "`range(n)` always stops one short of `n`, and a loop's variable keeps its final value after the loop ends rather than disappearing - so `range(20, 5, -5)` stops at 10 and never reaches 5 (the step of -5 from 20 lands on 15, 10, then stops before 5). Every `for` loop can be rewritten as a `while` loop, but not every `while` loop can be rewritten as a `for` loop - a loop that keeps asking for input until it is valid has no fixed count of repetitions to hand to `range()`. A `for` loop can also iterate directly over a string's characters with no `range()` at all."
---

Select **all** statements that are true about `for` loops.
