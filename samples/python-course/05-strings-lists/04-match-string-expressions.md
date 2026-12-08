---
id: m05-match-string-expressions
title: Match string expressions to their results
kind: matching
points: 1
tags: [module-05, code-output]
pairs:
  - left: "word[0]"
    right: "c"
  - left: "word[3:6]"
    right: "put"
  - left: "word.upper()"
    right: "COMPUTER"
  - left: "len(word)"
    right: "8"
distractors: ["PUT", "Computer"]
feedback:
  general: "Given `word = \"computer\"`: `word[0]` indexes the first character, `word[3:6]` slices out the characters at positions 3, 4, and 5 (\"put\"), `word.upper()` returns a new all-uppercase string, and `len(word)` counts all 8 characters."
---

Given this string:

```
word = "computer"
```

Match each expression to the value it produces.
