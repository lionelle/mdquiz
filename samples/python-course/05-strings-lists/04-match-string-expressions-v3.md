---
id: m05-match-string-expressions-v3
title: Match string expressions to their results - v3
kind: matching
points: 1
tags: [module-05, code-output]
pairs:
  - left: "word[-1]"
    right: "a"
  - left: "word[1:4]"
    right: "mbr"
  - left: "word.upper()"
    right: "UMBRELLA"
  - left: "len(word)"
    right: "8"
distractors: ["MBR", "Umbrella"]
feedback:
  general: "Given `word = \"umbrella\"`: `word[-1]` indexes the last character, `word[1:4]` slices out the characters at positions 1, 2, and 3 (\"mbr\"), `word.upper()` returns a new all-uppercase string, and `len(word)` counts all 8 characters."
---

Given this string:

```
word = "umbrella"
```

Match each expression to the value it produces.
