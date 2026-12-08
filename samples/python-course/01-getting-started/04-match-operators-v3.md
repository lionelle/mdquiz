---
id: m01-match-operators-v3
title: Match expressions to their values - variation 3
kind: matching
points: 1
tags: [module-01, code-output]
pairs:
  - left: "15 // 2"
    right: "7"
  - left: "15 % 2"
    right: "1"
  - left: "15 / 2"
    right: "7.5"
  - left: "'15' + '2'"
    right: "152"
  - left: "4 ** 3"
    right: "64"
distractors: ["30", "17"]
feedback:
  general: "`//` is integer division, `%` is remainder, `/` always gives a float, `+` on two strings concatenates them (so '15' + '2' is '152', not 17), and `**` is exponentiation."
---

Match each Python expression to the value it evaluates to.
