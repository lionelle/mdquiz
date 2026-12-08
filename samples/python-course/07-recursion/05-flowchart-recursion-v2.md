---
id: m07-flowchart-recursion-v2
title: Trace a recursive flowchart
kind: multiple_select
points: 1
tags: [module-07, flowchart]
choices:
  - text: "For n = 5, it returns 3."
    correct: true
  - text: "For n = 6, it returns 3."
    correct: true
  - text: "It counts how many times 2 can be subtracted from n before the result drops to 0 or below."
    correct: true
  - text: "For n = 2, it returns 2."
  - text: "For n = 0, it returns 1."
feedback:
  general: "The base case returns 0 once n is 0 or below; otherwise the recursive step returns 1 plus reduce_count(n - 2), so the function counts how many times 2 can be subtracted from n. reduce_count(5) -> 1 + reduce_count(3) -> 1 + 1 + reduce_count(1) -> 1 + 1 + 1 + reduce_count(-1) -> 3. reduce_count(6) similarly walks 6, 4, 2, 0 for a count of 3. reduce_count(2) -> 1 + reduce_count(0), and reduce_count(0) hits the base case directly and returns 0, so reduce_count(2) is 1, not 2. reduce_count(0) hits the base case directly and returns 0, not 1."
---

The flowchart below describes a recursive function `reduce_count` that takes a number `n`.

```mermaid
flowchart TD
  A([Start: n]) --> B{n <= 0?}
  B -->|Yes| C[/Return 0/]
  B -->|No| D[/Return 1 + reduce_count of n - 2/]
```

Select **every** statement that is true about it.
