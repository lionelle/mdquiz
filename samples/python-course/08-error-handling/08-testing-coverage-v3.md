---
id: m08-testing-coverage-v3
title: Pick tests that cover every path (v3)
kind: multiple_select
points: 1
tags: [module-08, testing]
choices:
  - text: '`word_count_category(99)`, returns `"short"`'
    correct: true
  - text: '`word_count_category(100)`, returns `"medium"`'
    correct: true
  - text: '`word_count_category(-50)`, raises `ValueError`'
  - text: '`word_count_category(2000)`, returns `"long"`'
feedback:
  general: 'The function has four execution paths: raise (count < 0), "short", "medium", and "long". The tests you already have, `word_count_category(-1)` and `word_count_category(1000)`, cover the raise and "long" paths, so you still need the "short" and "medium" paths. Boundary values make the best choices: 99 is the last "short" and 100 is the first "medium", right at the cutoff. Testing another negative or another long value only re-covers a path you have already tested.'
---

Consider this function:

```python
def word_count_category(count: int) -> str:
    if count < 0:
        raise ValueError("count cannot be negative")
    if count < 100:
        return "short"
    if count < 500:
        return "medium"
    return "long"
```

You have already written tests for `word_count_category(-1)` (raises `ValueError`) and `word_count_category(1000)` (returns `"long"`). Select **every** additional test case needed so that **each** execution path runs at least once.
