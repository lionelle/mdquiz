---
id: m07-flowchart-recursion-v3
title: Trace a recursive flowchart
kind: multiple_select
points: 1
tags: [module-07, flowchart]
choices:
  - text: "For n = 9, it returns 3."
    correct: true
  - text: "For n = 12, it returns 3."
    correct: true
  - text: "It counts how many times 4 can be subtracted from n before the result drops to 0 or below."
    correct: true
  - text: "For n = 2, it returns 2."
  - text: "For n = 0, it returns 1."
feedback:
  general: "The base case returns 0 once n is 0 or below; otherwise the recursive step returns 1 plus drop_count(n - 4), so the function counts how many times 4 can be subtracted from n. drop_count(9) -> 1 + drop_count(5) -> 1 + 1 + drop_count(1) -> 1 + 1 + 1 + drop_count(-3) -> 3. drop_count(12) similarly walks 12, 8, 4, 0 for a count of 3. drop_count(2) -> 1 + drop_count(-2), and drop_count(-2) hits the base case directly and returns 0, so drop_count(2) is 1, not 2. drop_count(0) hits the base case directly and returns 0, not 1."
---

The flowchart below describes a recursive function `drop_count` that takes a number `n`.

```mermaid
flowchart TD
  A([Start: n]) --> B{n <= 0?}
  B -->|Yes| C[/Return 0/]
  B -->|No| D[/Return 1 + drop_count of n - 4/]
```

Select **every** statement that is true about it.
