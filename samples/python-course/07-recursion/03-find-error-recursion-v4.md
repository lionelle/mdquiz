---
id: m07-find-error-recursion-v4
title: Find the error - missing base case
kind: multiple_select
points: 1
tags: [module-07, debugging]
choices:
  - text: "Line 1"
  - text: "Line 2"
    correct: true
  - text: "Line 3"
  - text: "Line 4"
  - text: "Line 6"
feedback:
  general: "`sum_by_twos(5)` decreases `n` by 2 each call: 5, 3, 1, -1, -3, ... it steps right over `n == 0` because 5 starts odd, so line 2's condition is never satisfied and the recursive step keeps calling `sum_by_twos(-1)`, `sum_by_twos(-3)`, and so on forever, until Python raises a `RecursionError`. Changing line 2 to `if n <= 0:` gives whichever value the descent lands on a base case that returns 0, the identity for addition."
---

This program should print `9` (5 + 3 + 1, stopping once the count reaches 0 or below), but it crashes with a `RecursionError`. Select **every** line that must be changed to fix it.

```
1  def sum_by_twos(n: int) -> int:
2      if n == 0:
3          return 0
4      return n + sum_by_twos(n - 2)
5
6  print(sum_by_twos(5))
```
