---
id: m04-match-while-loops
title: Match while-loop calls to their results
kind: matching
points: 1
tags: [module-04, code-output]
pairs:
  - left: "count_evens(4)"
    right: "2"
  - left: "count_evens(6)"
    right: "3"
  - left: "count_evens(9)"
    right: "4"
  - left: "count_evens(1)"
    right: "0"
distractors: ["1", "5"]
feedback:
  general: "`count_evens(n)` walks n, n-1, ..., 1 and counts how many of those values are even. count_evens(4) sees 4, 3, 2, 1 -> two evens (4, 2). count_evens(6) sees 6, 5, 4, 3, 2, 1 -> three evens (6, 4, 2). count_evens(9) sees 9 down to 1 -> four evens (8, 6, 4, 2). count_evens(1) sees only 1, which is odd, so the count is 0."
---

Given this function:

```
def count_evens(n: int) -> int:
    count = 0
    while n > 0:
        if n % 2 == 0:
            count += 1
        n -= 1
    return count
```

Match each call to the value it returns.
