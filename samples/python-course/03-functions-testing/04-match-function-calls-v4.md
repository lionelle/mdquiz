---
id: m03-match-function-calls-v4
title: Match function calls to return values
kind: matching
points: 1
tags: [module-03, code-output]
pairs:
  - left: "clamp_percent(-15)"
    right: "0"
  - left: "clamp_percent(50)"
    right: "50"
  - left: "clamp_percent(120)"
    right: "100"
  - left: "clamp_percent(99)"
    right: "99"
distractors: ["-15", "120"]
feedback:
  general: "`clamp_percent` forces the value into the range 0 to 100: anything below 0 returns 0, anything above 100 returns 100, otherwise the value is returned unchanged."
---

Given this function:

```
def clamp_percent(x: int) -> int:
    if x < 0:
        return 0
    if x > 100:
        return 100
    return x
```

Match each call to the value it returns.
