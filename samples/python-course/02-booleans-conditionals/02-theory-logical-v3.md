---
id: m02-theory-logical-v3
title: Boolean and logical operators (concepts) v3
kind: multiple_select
points: 1
tags: [module-02, theory]
choices:
  - text: '`a and b` requires both `a` and `b` to be True for the whole expression to be True.'
    correct: true
  - text: '`a or b` evaluates to True if `a` is True, `b` is True, or both are True.'
    correct: true
  - text: '`not False` evaluates to `True`.'
    correct: true
  - text: '`price == 20` immediately changes the value of `price` to `20`.'
  - text: '`and` and `or` cannot be combined with comparisons such as `price < 100`; they only work with the words `True` and `False`.'
feedback:
  general: 'and/or/not follow their truth tables (and: both must be True; or: at least one True; not: reverses). `price == 20` is a comparison that produces a Boolean - it does not assign anything, unlike `price = 20`. Logical operators combine comparisons freely, e.g. `price < 100 and price > 0`.'
---

Select **all** statements that are true about Python's boolean and logical operators.
