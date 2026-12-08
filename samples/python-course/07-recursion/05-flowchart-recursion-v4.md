---
id: m07-flowchart-recursion-v4
title: Trace a recursive flowchart
kind: multiple_select
points: 1
tags: [module-07, flowchart]
choices:
  - text: "For n = 11, it returns 3."
    correct: true
  - text: "For n = 15, it returns 3."
    correct: true
  - text: "It counts how many times 5 can be subtracted from n before the result drops to 0 or below."
    correct: true
  - text: "For n = 2, it returns 2."
  - text: "For n = 0, it returns 1."
feedback:
  general: "The base case returns 0 once n is 0 or below; otherwise the recursive step returns 1 plus shrink_count(n - 5), so the function counts how many times 5 can be subtracted from n. shrink_count(11) -> 1 + shrink_count(6) -> 1 + 1 + shrink_count(1) -> 1 + 1 + 1 + shrink_count(-4) -> 3. shrink_count(15) similarly walks 15, 10, 5, 0 for a count of 3. shrink_count(2) -> 1 + shrink_count(-3), and shrink_count(-3) hits the base case directly and returns 0, so shrink_count(2) is 1, not 2. shrink_count(0) hits the base case directly and returns 0, not 1."
---

The flowchart below describes a recursive function `shrink_count` that takes a number `n`.

```mermaid
flowchart TD
  A([Start: n]) --> B{n <= 0?}
  B -->|Yes| C[/Return 0/]
  B -->|No| D[/Return 1 + shrink_count of n - 5/]
```

Select **every** statement that is true about it.
