---
id: m03-testing-expose-bug-v2
title: Select the tests that expose the bug
kind: multiple_select
points: 1
tags: [module-03, testing]
choices:
  - text: '`in_window(9)`, expected `False`'
  - text: '`in_window(10)`, expected `True`'
    correct: true
  - text: '`in_window(15)`, expected `True`'
  - text: '`in_window(20)`, expected `True`'
    correct: true
  - text: '`in_window(21)`, expected `False`'
feedback:
  general: 'The function should include the endpoints (10 to 20 inclusive), but `10 < n < 20` leaves them out. So the code is only wrong at the two boundary values 10 and 20, where it returns `False` instead of `True`. Interior values like 15, and outside values like 9 and 21, happen to give the right answer - which is exactly why boundary tests matter: an off-by-one like `<` vs `<=` is only caught at the edges.'
---

The function below should return `True` when `n` is between 10 and 20 **inclusive**, but it has a bug:

```python
def in_window(n: int) -> bool:
    return 10 < n < 20
```

Each option lists an input and its **expected** result. Select **every** test case that would **fail** (revealing the bug) when run against this code.
