---
id: m04-match-while-loops-v4
title: Match while-loop calls to their results
kind: matching
points: 1
tags: [module-04, code-output]
pairs:
  - left: "count_multiples_of_5(10)"
    right: "2"
  - left: "count_multiples_of_5(17)"
    right: "3"
  - left: "count_multiples_of_5(4)"
    right: "0"
  - left: "count_multiples_of_5(20)"
    right: "4"
distractors: ["1", "5"]
feedback:
  general: "`count_multiples_of_5(n)` walks n, n-1, ..., 1 and counts how many of those values are multiples of 5. count_multiples_of_5(10) sees 10 down to 1 -> two multiples (10, 5). count_multiples_of_5(17) sees 17 down to 1 -> three multiples (15, 10, 5). count_multiples_of_5(4) sees 4, 3, 2, 1 -> zero multiples of 5. count_multiples_of_5(20) sees 20 down to 1 -> four multiples (20, 15, 10, 5)."
---

Given this function:

```
def count_multiples_of_5(n: int) -> int:
    count = 0
    while n > 0:
        if n % 5 == 0:
            count += 1
        n -= 1
    return count
```

Match each call to the value it returns.
