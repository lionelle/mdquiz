---
id: m07-match-recursion-calls
title: Match recursive calls to return values
kind: matching
points: 1
tags: [module-07, code-output]
pairs:
  - left: "power(2, 0)"
    right: "1"
  - left: "power(2, 3)"
    right: "8"
  - left: "power(3, 2)"
    right: "9"
  - left: "power(5, 1)"
    right: "5"
distractors: ["6", "16"]
feedback:
  general: "`power(base, exp)` multiplies `base` by itself `exp` times: the base case `exp == 0` returns 1, and each recursive step returns `base * power(base, exp - 1)`. So `power(2, 0)` is 1, `power(2, 3)` is 2 * 2 * 2 = 8, `power(3, 2)` is 3 * 3 = 9, and `power(5, 1)` is 5 * 1 = 5."
---

Given this function:

```
def power(base: int, exp: int) -> int:
    if exp == 0:
        return 1
    return base * power(base, exp - 1)
```

Match each call to the value it returns.
