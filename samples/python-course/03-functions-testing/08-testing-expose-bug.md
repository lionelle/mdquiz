---
id: m03-testing-expose-bug
title: Select the tests that expose the bug
kind: multiple_select
points: 1
tags: [module-03, testing]
choices:
  - text: '`in_range(0)`, expected `False`'
  - text: '`in_range(1)`, expected `True`'
    correct: true
  - text: '`in_range(3)`, expected `True`'
  - text: '`in_range(5)`, expected `True`'
    correct: true
  - text: '`in_range(6)`, expected `False`'
feedback:
  general: 'The function should include the endpoints (1 to 5 inclusive), but `1 < n < 5` leaves them out. So the code is only wrong at the two boundary values 1 and 5, where it returns `False` instead of `True`. Interior values like 3, and outside values like 0 and 6, happen to give the right answer - which is exactly why boundary tests matter: an off-by-one like `<` vs `<=` is only caught at the edges.'
---

The function below should return `True` when `n` is between 1 and 5 **inclusive**, but it has a bug:

```python
def in_range(n: int) -> bool:
    return 1 < n < 5
```

Each option lists an input and its **expected** result. Select **every** test case that would **fail** (revealing the bug) when run against this code.
