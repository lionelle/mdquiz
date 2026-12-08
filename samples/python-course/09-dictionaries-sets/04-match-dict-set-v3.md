---
id: m09-match-dict-set-v3
title: Match dictionary/set expressions to their results
kind: matching
points: 1
tags: [module-09, code-output]
pairs:
  - left: "stock[\"nail\"]"
    right: "200"
  - left: "\"screw\" in stock"
    right: "True"
  - left: "\"wrench\" in stock"
    right: "False"
  - left: "len(letters)"
    right: "5"
distractors: ["8", "3"]
feedback:
  general: "`in` on a dictionary checks its keys: \"screw\" is a key so the result is True, but \"wrench\" is not a key at all. `stock[\"nail\"]` looks up the value stored at that key, and `letters` has five distinct elements."
---

Given:

```
stock = {"hammer": 8, "nail": 200, "screw": 150}
letters = {"a", "e", "i", "o", "u"}
```

Match each expression to its result.
