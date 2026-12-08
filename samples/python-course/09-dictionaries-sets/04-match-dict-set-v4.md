---
id: m09-match-dict-set-v4
title: Match dictionary/set expressions to their results
kind: matching
points: 1
tags: [module-09, code-output]
pairs:
  - left: "scores[\"math\"]"
    right: "95"
  - left: "\"gym\" in scores"
    right: "True"
  - left: "\"music\" in scores"
    right: "False"
  - left: "len(tags)"
    right: "2"
distractors: ["70", "88"]
feedback:
  general: "`in` on a dictionary checks its keys: \"gym\" is a key so the result is True, but \"music\" is not a key at all. `scores[\"math\"]` looks up the value stored at that key, and `tags` has two distinct elements."
---

Given:

```
scores = {"art": 70, "math": 95, "gym": 88}
tags = {"red", "green"}
```

Match each expression to its result.
