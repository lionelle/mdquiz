---
id: m09-match-dict-set
title: Match dictionary/set expressions to their results
kind: matching
points: 1
tags: [module-09, code-output]
pairs:
  - left: "inventory[\"pencil\"]"
    right: "12"
  - left: "\"eraser\" in inventory"
    right: "True"
  - left: "\"marker\" in inventory"
    right: "False"
  - left: "len(colors)"
    right: "3"
distractors: ["5", "2"]
feedback:
  general: "`in` on a dictionary checks its keys: \"eraser\" is a key so the result is True, but \"marker\" is not a key at all. `inventory[\"pencil\"]` looks up the value stored at that key, and `colors` has three distinct elements."
---

Given:

```
inventory = {"pen": 5, "pencil": 12, "eraser": 3}
colors = {"red", "blue", "green"}
```

Match each expression to its result.
