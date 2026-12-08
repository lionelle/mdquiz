---
id: m04-match-while-loops-v2
title: Match while-loop calls to their results
kind: matching
points: 1
tags: [module-04, code-output]
pairs:
  - left: "count_odds(5)"
    right: "3"
  - left: "count_odds(8)"
    right: "4"
  - left: "count_odds(3)"
    right: "2"
  - left: "count_odds(10)"
    right: "5"
distractors: ["1", "6"]
feedback:
  general: "`count_odds(n)` walks n, n-1, ..., 1 and counts how many of those values are odd. count_odds(5) sees 5, 4, 3, 2, 1 -> three odds (5, 3, 1). count_odds(8) sees 8 down to 1 -> four odds (7, 5, 3, 1). count_odds(3) sees 3, 2, 1 -> two odds (3, 1). count_odds(10) sees 10 down to 1 -> five odds (9, 7, 5, 3, 1)."
---

Given this function:

```
def count_odds(n: int) -> int:
    count = 0
    while n > 0:
        if n % 2 != 0:
            count += 1
        n -= 1
    return count
```

Match each call to the value it returns.
