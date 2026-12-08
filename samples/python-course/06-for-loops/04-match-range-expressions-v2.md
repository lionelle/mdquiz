---
id: m06-match-range-expressions-v2
title: Match range expressions to their results
kind: matching
points: 1
tags: [module-06, code-output]
pairs:
  - left: "range(6)"
    right: "0, 1, 2, 3, 4, 5"
  - left: "range(3, 7)"
    right: "3, 4, 5, 6"
  - left: "range(2, 14, 4)"
    right: "2, 6, 10"
  - left: "range(6, 0, -1)"
    right: "6, 5, 4, 3, 2, 1"
  - left: "for c in \"dog\":"
    right: "d, o, g"
distractors: ["0, 1, 2, 3, 4, 5, 6", "2, 6, 10, 14"]
feedback:
  general: "`range(6)` starts at 0 and stops before 6. `range(3, 7)` starts at 3 and stops before 7. `range(2, 14, 4)` steps by 4 from 2 and stops before 14, so it never reaches 14. `range(6, 0, -1)` counts down and stops before 0, so it reaches 1 but not 0. Iterating over the string \"dog\" with a `for` loop visits each character in order. The distractors show the common off-by-one mistake of including the stop value."
---

Match each expression to the sequence of values a `for` loop would produce from it.
