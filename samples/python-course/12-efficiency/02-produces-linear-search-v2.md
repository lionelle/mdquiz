---
id: m12-produces-linear-search-v2
title: Evaluate a linear search call
kind: fill_in_blank
points: 1
tags: [module-12, code-output]
blanks:
  a:
    answers: ["3"]
    match: exact
  b:
    answers: ["5"]
    match: exact
---

Given this function:

```
def linear_search(items: list, target: int) -> int:
    for i in range(len(items)):
        if items[i] == target:
            return i
    return -1
```

- `linear_search([5, 11, 18, 27, 33], 27)` returns {{a}}
- Searching that same list for `33` makes {{b}} comparisons between `items[i]` and `target` (one comparison per index checked, starting at index 0) before it is found

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
