---
id: m07-match-recursion-calls-v3
title: Match recursive calls to return values
kind: matching
points: 1
tags: [module-07, code-output]
pairs:
  - left: "geo_pow(5, 0)"
    right: "1"
  - left: "geo_pow(2, 3)"
    right: "8"
  - left: "geo_pow(3, 3)"
    right: "27"
  - left: "geo_pow(4, 1)"
    right: "4"
distractors: ["16", "9"]
feedback:
  general: "`geo_pow(base, exp)` multiplies `base` by itself `exp` times: the base case `exp == 0` returns 1, and each recursive step returns `base * geo_pow(base, exp - 1)`. So `geo_pow(5, 0)` is 1, `geo_pow(2, 3)` is 2 * 2 * 2 = 8, `geo_pow(3, 3)` is 3 * 3 * 3 = 27, and `geo_pow(4, 1)` is 4 * 1 = 4."
---

Given this function:

```
def geo_pow(base: int, exp: int) -> int:
    if exp == 0:
        return 1
    return base * geo_pow(base, exp - 1)
```

Match each call to the value it returns.
