---
id: m09-match-dict-set-v2
title: Match dictionary/set expressions to their results
kind: matching
points: 1
tags: [module-09, code-output]
pairs:
  - left: "prices[\"cherry\"]"
    right: "9"
  - left: "\"banana\" in prices"
    right: "True"
  - left: "\"grape\" in prices"
    right: "False"
  - left: "len(sizes)"
    right: "4"
distractors: ["6", "3"]
feedback:
  general: "`in` on a dictionary checks its keys: \"banana\" is a key so the result is True, but \"grape\" is not a key at all. `prices[\"cherry\"]` looks up the value stored at that key, and `sizes` has four distinct elements."
---

Given:

```
prices = {"apple": 2, "banana": 4, "cherry": 9}
sizes = {"S", "M", "L", "XL"}
```

Match each expression to its result.
