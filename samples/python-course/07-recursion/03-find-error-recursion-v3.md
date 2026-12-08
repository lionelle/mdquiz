---
id: m07-find-error-recursion-v3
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
  general: "`product_by_twos(6)` decreases `n` by 2 each call: 6, 4, 2, 0, -2, ... it steps right over `n == 1` because 6 starts even, so line 2's condition is never satisfied and the recursive step keeps calling `product_by_twos(-2)`, `product_by_twos(-4)`, and so on forever, until Python raises a `RecursionError`. Changing line 2 to `if n <= 1:` gives whichever value the descent lands on a base case that returns 1, the identity for multiplication."
---

This program should print `48` (6 * 4 * 2, stopping once the count reaches 1 or below), but it crashes with a `RecursionError`. Select **every** line that must be changed to fix it.

```
1  def product_by_twos(n: int) -> int:
2      if n == 1:
3          return 1
4      return n * product_by_twos(n - 2)
5
6  print(product_by_twos(6))
```
