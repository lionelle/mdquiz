---
id: m01-match-operators
title: Match expressions to their values
kind: matching
points: 1
tags: [module-01, code-output]
pairs:
  - left: "7 // 2"
    right: "3"
  - left: "7 % 2"
    right: "1"
  - left: "7 / 2"
    right: "3.5"
  - left: "'7' + '2'"
    right: "72"
  - left: "2 ** 3"
    right: "8"
distractors: ["14", "9"]
feedback:
  general: "`//` is integer division, `%` is remainder, `/` always gives a float, `+` on two strings concatenates them (so '7' + '2' is '72', not 9), and `**` is exponentiation."
---

Match each Python expression to the value it evaluates to.
