---
id: m01-match-operators-v2
title: Match expressions to their values - variation 2
kind: matching
points: 1
tags: [module-01, code-output]
pairs:
  - left: "9 // 4"
    right: "2"
  - left: "9 % 4"
    right: "1"
  - left: "9 / 4"
    right: "2.25"
  - left: "'9' + '4'"
    right: "94"
  - left: "3 ** 2"
    right: "9"
distractors: ["36", "13"]
feedback:
  general: "`//` is integer division, `%` is remainder, `/` always gives a float, `+` on two strings concatenates them (so '9' + '4' is '94', not 13), and `**` is exponentiation."
---

Match each Python expression to the value it evaluates to.
