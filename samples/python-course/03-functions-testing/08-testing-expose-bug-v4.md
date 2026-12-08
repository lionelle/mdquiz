---
id: m03-testing-expose-bug-v4
title: Select the tests that expose the bug
kind: multiple_select
points: 1
tags: [module-03, testing]
choices:
  - text: '`in_small_range(0)`, expected `False`'
  - text: '`in_small_range(1)`, expected `True`'
  - text: '`in_small_range(3)`, expected `True`'
  - text: '`in_small_range(5)`, expected `True`'
    correct: true
  - text: '`in_small_range(6)`, expected `False`'
feedback:
  general: 'The function should include the upper endpoint (n = 5), but `1 <= n <= 4` stops one short. So the code is only wrong at n = 5, where it returns `False` instead of `True`. Values like 1 and 3 inside the range, and values like 0 and 6 outside it, happen to give the right answer - which is exactly why boundary tests matter: an off-by-one in the upper bound is only caught at that edge.'
---

The function below should return `True` when `n` is between 1 and 5 **inclusive**, but it has a bug:

```python
def in_small_range(n: int) -> bool:
    return 1 <= n <= 4
```

Each option lists an input and its **expected** result. Select **every** test case that would **fail** (revealing the bug) when run against this code.
