---
id: m09-produces-dict-count
title: Evaluate a dictionary-building function
kind: fill_in_blank
points: 1
tags: [module-09, code-output]
blanks:
  a:
    answers: ["3"]
    match: exact
  b:
    answers: ["2"]
    match: exact
  c:
    answers: ["3"]
    match: exact
---

Given this function:

```
def count_letters(word: str) -> dict[str, int]:
    counts = {}
    for letter in word:
        if letter in counts:
            counts[letter] = counts[letter] + 1
        else:
            counts[letter] = 1
    return counts
```

For `result = count_letters("banana")`:

- `result["a"]` is {{a}}
- `result["n"]` is {{b}}
- `len(result)` is {{c}}

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
