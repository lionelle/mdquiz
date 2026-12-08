---
id: m06-match-range-expressions
title: Match range expressions to their results
kind: matching
points: 1
tags: [module-06, code-output]
pairs:
  - left: "range(5)"
    right: "0, 1, 2, 3, 4"
  - left: "range(2, 5)"
    right: "2, 3, 4"
  - left: "range(1, 10, 3)"
    right: "1, 4, 7"
  - left: "range(5, 0, -1)"
    right: "5, 4, 3, 2, 1"
  - left: "for c in \"cat\":"
    right: "c, a, t"
distractors: ["0, 1, 2, 3, 4, 5", "1, 4, 7, 10"]
feedback:
  general: "`range(5)` starts at 0 and stops before 5. `range(2, 5)` starts at 2 and stops before 5. `range(1, 10, 3)` steps by 3 from 1 and stops before 10, so it never reaches 10. `range(5, 0, -1)` counts down and stops before 0, so it reaches 1 but not 0. Iterating over the string \"cat\" with a `for` loop visits each character in order. The distractors show the common off-by-one mistake of including the stop value."
---

Match each expression to the sequence of values a `for` loop would produce from it.
