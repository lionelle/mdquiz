---
id: m04-match-while-loops-v3
title: Match while-loop calls to their results
kind: matching
points: 1
tags: [module-04, code-output]
pairs:
  - left: "count_multiples_of_3(9)"
    right: "3"
  - left: "count_multiples_of_3(12)"
    right: "4"
  - left: "count_multiples_of_3(5)"
    right: "1"
  - left: "count_multiples_of_3(2)"
    right: "0"
distractors: ["2", "5"]
feedback:
  general: "`count_multiples_of_3(n)` walks n, n-1, ..., 1 and counts how many of those values are multiples of 3. count_multiples_of_3(9) sees 9 down to 1 -> three multiples (9, 6, 3). count_multiples_of_3(12) sees 12 down to 1 -> four multiples (12, 9, 6, 3). count_multiples_of_3(5) sees 5, 4, 3, 2, 1 -> one multiple (3). count_multiples_of_3(2) sees 2, 1 -> zero multiples of 3."
---

Given this function:

```
def count_multiples_of_3(n: int) -> int:
    count = 0
    while n > 0:
        if n % 3 == 0:
            count += 1
        n -= 1
    return count
```

Match each call to the value it returns.
