---
id: m02-theory-logical-v2
title: Boolean and logical operators (concepts) v2
kind: multiple_select
points: 1
tags: [module-02, theory]
choices:
  - text: '`a or b` is False only when both `a` and `b` are False.'
    correct: true
  - text: '`a and b` is False when at least one of `a` or `b` is False.'
    correct: true
  - text: '`not` reverses a Boolean value, so `not True` is `False`.'
    correct: true
  - text: '`total = 100` is a Boolean expression that evaluates to True.'
  - text: '`and` and `or` can only join the literals `True` and `False`, not comparisons like `total > 50`.'
feedback:
  general: 'and/or/not follow their truth tables (or: False only when both are False; and: False when either is False; not: reverses). `total = 100` is assignment, not a comparison - a Boolean test uses `==`. Logical operators combine comparisons freely, e.g. `total > 50 and total < 200`.'
---

Select **all** statements that are true about Python's boolean and logical operators.
