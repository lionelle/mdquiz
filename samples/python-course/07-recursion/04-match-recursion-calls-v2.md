---
id: m07-match-recursion-calls-v2
title: Match recursive calls to return values
kind: matching
points: 1
tags: [module-07, code-output]
pairs:
  - left: "raise_power(3, 0)"
    right: "1"
  - left: "raise_power(2, 4)"
    right: "16"
  - left: "raise_power(5, 2)"
    right: "25"
  - left: "raise_power(6, 1)"
    right: "6"
distractors: ["36", "8"]
feedback:
  general: "`raise_power(base, exp)` multiplies `base` by itself `exp` times: the base case `exp == 0` returns 1, and each recursive step returns `base * raise_power(base, exp - 1)`. So `raise_power(3, 0)` is 1, `raise_power(2, 4)` is 2 * 2 * 2 * 2 = 16, `raise_power(5, 2)` is 5 * 5 = 25, and `raise_power(6, 1)` is 6 * 1 = 6."
---

Given this function:

```
def raise_power(base: int, exp: int) -> int:
    if exp == 0:
        return 1
    return base * raise_power(base, exp - 1)
```

Match each call to the value it returns.
