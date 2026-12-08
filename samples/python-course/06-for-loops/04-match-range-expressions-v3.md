---
id: m06-match-range-expressions-v3
title: Match range expressions to their results
kind: matching
points: 1
tags: [module-06, code-output]
pairs:
  - left: "range(7)"
    right: "0, 1, 2, 3, 4, 5, 6"
  - left: "range(4, 9)"
    right: "4, 5, 6, 7, 8"
  - left: "range(1, 19, 3)"
    right: "1, 4, 7, 10, 13, 16"
  - left: "range(8, 1, -2)"
    right: "8, 6, 4, 2"
  - left: "for c in \"sun\":"
    right: "s, u, n"
distractors: ["0, 1, 2, 3, 4, 5, 6, 7", "1, 4, 7, 10, 13, 16, 19"]
feedback:
  general: "`range(7)` starts at 0 and stops before 7. `range(4, 9)` starts at 4 and stops before 9. `range(1, 19, 3)` steps by 3 from 1 and stops before 19, so it never reaches 19. `range(8, 1, -2)` counts down by 2 and stops before 1, so it reaches 2 but not 1. Iterating over the string \"sun\" with a `for` loop visits each character in order. The distractors show the common off-by-one mistake of including the stop value."
---

Match each expression to the sequence of values a `for` loop would produce from it.
