---
id: m03-testing-expose-bug-v3
title: Select the tests that expose the bug
kind: multiple_select
points: 1
tags: [module-03, testing]
choices:
  - text: '`valid_percent(-5)`, expected `False`'
  - text: '`valid_percent(0)`, expected `True`'
    correct: true
  - text: '`valid_percent(50)`, expected `True`'
  - text: '`valid_percent(100)`, expected `True`'
    correct: true
  - text: '`valid_percent(105)`, expected `False`'
feedback:
  general: 'The function should include the endpoints (0 to 100 inclusive), but `0 < n < 100` leaves them out. So the code is only wrong at the two boundary values 0 and 100, where it returns `False` instead of `True`. Interior values like 50, and outside values like -5 and 105, happen to give the right answer - which is exactly why boundary tests matter: an off-by-one like `<` vs `<=` is only caught at the edges.'
---

The function below should return `True` when `n` is between 0 and 100 **inclusive**, but it has a bug:

```python
def valid_percent(n: int) -> bool:
    return 0 < n < 100
```

Each option lists an input and its **expected** result. Select **every** test case that would **fail** (revealing the bug) when run against this code.
