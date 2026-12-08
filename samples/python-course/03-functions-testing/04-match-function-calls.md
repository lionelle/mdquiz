---
id: m03-match-function-calls
title: Match function calls to return values
kind: matching
points: 1
tags: [module-03, code-output]
pairs:
  - left: "clamp(-4)"
    right: "0"
  - left: "clamp(6)"
    right: "6"
  - left: "clamp(20)"
    right: "10"
  - left: "clamp(9)"
    right: "9"
distractors: ["-4", "20"]
feedback:
  general: "`clamp` forces the value into the range 0 to 10: anything below 0 returns 0, anything above 10 returns 10, otherwise the value is returned unchanged."
---

Given this function:

```
def clamp(x: int) -> int:
    if x < 0:
        return 0
    if x > 10:
        return 10
    return x
```

Match each call to the value it returns.
