---
id: m07-match-recursion-calls-v4
title: Match recursive calls to return values
kind: matching
points: 1
tags: [module-07, code-output]
pairs:
  - left: "compute_power(4, 0)"
    right: "1"
  - left: "compute_power(3, 4)"
    right: "81"
  - left: "compute_power(5, 2)"
    right: "25"
  - left: "compute_power(7, 1)"
    right: "7"
distractors: ["49", "15"]
feedback:
  general: "`compute_power(base, exp)` multiplies `base` by itself `exp` times: the base case `exp == 0` returns 1, and each recursive step returns `base * compute_power(base, exp - 1)`. So `compute_power(4, 0)` is 1, `compute_power(3, 4)` is 3 * 3 * 3 * 3 = 81, `compute_power(5, 2)` is 5 * 5 = 25, and `compute_power(7, 1)` is 7 * 1 = 7."
---

Given this function:

```
def compute_power(base: int, exp: int) -> int:
    if exp == 0:
        return 1
    return base * compute_power(base, exp - 1)
```

Match each call to the value it returns.
