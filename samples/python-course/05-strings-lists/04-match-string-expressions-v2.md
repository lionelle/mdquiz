---
id: m05-match-string-expressions-v2
title: Match string expressions to their results - v2
kind: matching
points: 1
tags: [module-05, code-output]
pairs:
  - left: "word[0]"
    right: "k"
  - left: "word[2:5]"
    right: "ybo"
  - left: "word.upper()"
    right: "KEYBOARD"
  - left: "len(word)"
    right: "8"
distractors: ["YBO", "Keyboard"]
feedback:
  general: "Given `word = \"keyboard\"`: `word[0]` indexes the first character, `word[2:5]` slices out the characters at positions 2, 3, and 4 (\"ybo\"), `word.upper()` returns a new all-uppercase string, and `len(word)` counts all 8 characters."
---

Given this string:

```
word = "keyboard"
```

Match each expression to the value it produces.
