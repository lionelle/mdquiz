---
id: m03-match-function-calls-v2
title: Match function calls to return values
kind: matching
points: 1
tags: [module-03, code-output]
pairs:
  - left: "clamp(2)"
    right: "5"
  - left: "clamp(10)"
    right: "10"
  - left: "clamp(23)"
    right: "15"
  - left: "clamp(14)"
    right: "14"
distractors: ["2", "23"]
feedback:
  general: "`clamp` forces the value into the range 5 to 15: anything below 5 returns 5, anything above 15 returns 15, otherwise the value is returned unchanged."
---

Given this function:

```
def clamp(x: int) -> int:
    if x < 5:
        return 5
    if x > 15:
        return 15
    return x
```

Match each call to the value it returns.
