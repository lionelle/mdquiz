---
id: m09-produces-dict-count-v4
title: Evaluate a dictionary-building function
kind: fill_in_blank
points: 1
tags: [module-09, code-output]
blanks:
  a:
    answers: ["2"]
    match: exact
  b:
    answers: ["1"]
    match: exact
  c:
    answers: ["8"]
    match: exact
---

Given this function:

```
def char_counts(word: str) -> dict[str, int]:
    counts = {}
    for letter in word:
        if letter in counts:
            counts[letter] = counts[letter] + 1
        else:
            counts[letter] = 1
    return counts
```

For `result = char_counts("programming")`:

- `result["r"]` is {{a}}
- `result["p"]` is {{b}}
- `len(result)` is {{c}}

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
