---
id: m06-match-range-expressions-v4
title: Match range expressions to their results
kind: matching
points: 1
tags: [module-06, code-output]
pairs:
  - left: "range(9)"
    right: "0, 1, 2, 3, 4, 5, 6, 7, 8"
  - left: "range(5, 11)"
    right: "5, 6, 7, 8, 9, 10"
  - left: "range(3, 18, 5)"
    right: "3, 8, 13"
  - left: "range(10, 2, -3)"
    right: "10, 7, 4"
  - left: "for c in \"fox\":"
    right: "f, o, x"
distractors: ["0, 1, 2, 3, 4, 5, 6, 7, 8, 9", "3, 8, 13, 18"]
feedback:
  general: "`range(9)` starts at 0 and stops before 9. `range(5, 11)` starts at 5 and stops before 11. `range(3, 18, 5)` steps by 5 from 3 and stops before 18, so it never reaches 18. `range(10, 2, -3)` counts down by 3 and stops before 2, so it reaches 4 but not 2. Iterating over the string \"fox\" with a `for` loop visits each character in order. The distractors show the common off-by-one mistake of including the stop value."
---

Match each expression to the sequence of values a `for` loop would produce from it.
