---
id: m09-produces-dict-count-v3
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
    answers: ["6"]
    match: exact
---

Given this function:

```
def tally_letters(s: str) -> dict[str, int]:
    tally = {}
    for c in s:
        if c in tally:
            tally[c] = tally[c] + 1
        else:
            tally[c] = 1
    return tally
```

For `result = tally_letters("bookkeeper")`:

- `result["e"]` is {{a}}
- `result["k"]` is {{b}}
- `len(result)` is {{c}}

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
