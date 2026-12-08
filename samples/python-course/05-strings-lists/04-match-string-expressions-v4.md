---
id: m05-match-string-expressions-v4
title: Match string expressions to their results - v4
kind: matching
points: 1
tags: [module-05, code-output]
pairs:
  - left: "word[3]"
    right: "g"
  - left: "word[0:4]"
    right: "peng"
  - left: "word.upper()"
    right: "PENGUIN"
  - left: "len(word)"
    right: "7"
distractors: ["PENG", "Penguin"]
feedback:
  general: "Given `word = \"penguin\"`: `word[3]` indexes the fourth character, `word[0:4]` slices out the characters at positions 0, 1, 2, and 3 (\"peng\"), `word.upper()` returns a new all-uppercase string, and `len(word)` counts all 7 characters."
---

Given this string:

```
word = "penguin"
```

Match each expression to the value it produces.
