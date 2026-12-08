---
id: m02-theory-logical-v4
title: Boolean and logical operators (concepts) v4
kind: multiple_select
points: 1
tags: [module-02, theory]
choices:
  - text: 'Applying `not` twice, as in `not (not True)`, returns `True`.'
    correct: true
  - text: 'If `a` is False, then `a and b` is False regardless of the value of `b`.'
    correct: true
  - text: 'If `a` is True, then `a or b` is True regardless of the value of `b`.'
    correct: true
  - text: '`count = 0` is a Boolean expression that evaluates to False.'
  - text: '`and` and `or` only accept the literal words `True`/`False` as operands, so `count > 0 and count < 10` would be invalid.'
feedback:
  general: 'A double `not` cancels out. In `a and b`, a False `a` forces the whole expression False no matter what `b` is; in `a or b`, a True `a` forces the whole expression True no matter what `b` is. `count = 0` is assignment, not a comparison - a Boolean test uses `==`. Logical operators combine comparisons freely, e.g. `count > 0 and count < 10`.'
---

Select **all** statements that are true about Python's boolean and logical operators.
