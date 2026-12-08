---
id: m09-produces-dict-count-v2
title: Evaluate a dictionary-building function
kind: fill_in_blank
points: 1
tags: [module-09, code-output]
blanks:
  a:
    answers: ["1"]
    match: exact
  b:
    answers: ["2"]
    match: exact
  c:
    answers: ["4"]
    match: exact
---

Given this function:

```
def letter_frequencies(text: str) -> dict[str, int]:
    freq = {}
    for ch in text:
        if ch in freq:
            freq[ch] = freq[ch] + 1
        else:
            freq[ch] = 1
    return freq
```

For `result = letter_frequencies("mississippi")`:

- `result["m"]` is {{a}}
- `result["p"]` is {{b}}
- `len(result)` is {{c}}

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
