---
id: m03-match-function-calls-v3
title: Match function calls to return values
kind: matching
points: 1
tags: [module-03, code-output]
pairs:
  - left: "clip(-25)"
    right: "-10"
  - left: "clip(5)"
    right: "5"
  - left: "clip(15)"
    right: "10"
  - left: "clip(-3)"
    right: "-3"
distractors: ["-25", "15"]
feedback:
  general: "`clip` forces the value into the range -10 to 10: anything below -10 returns -10, anything above 10 returns 10, otherwise the value is returned unchanged."
---

Given this function:

```
def clip(x: int) -> int:
    if x < -10:
        return -10
    if x > 10:
        return 10
    return x
```

Match each call to the value it returns.
