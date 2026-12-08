---
id: m07-flowchart-recursion
title: Trace a recursive flowchart
kind: multiple_select
points: 1
tags: [module-07, flowchart]
choices:
  - text: "For n = 7, it returns 3."
    correct: true
  - text: "For n = 9, it returns 3."
    correct: true
  - text: "It counts how many times 3 can be subtracted from n before the result drops to 0 or below."
    correct: true
  - text: "For n = 2, it returns 2."
  - text: "For n = 0, it returns 1."
feedback:
  general: "The base case returns 0 once n is 0 or below; otherwise the recursive step returns 1 plus steps(n - 3), so the function counts how many times 3 can be subtracted from n. steps(7) -> 1 + steps(4) -> 1 + 1 + steps(1) -> 1 + 1 + 1 + steps(-2) -> 3. steps(9) similarly walks 9, 6, 3, 0 for a count of 3. steps(2) -> 1 + steps(-1) -> 1, not 2, and steps(0) hits the base case directly and returns 0, not 1."
---

The flowchart below describes a recursive function `steps` that takes a number `n`.

```mermaid
flowchart TD
  A([Start: n]) --> B{n <= 0?}
  B -->|Yes| C[/Return 0/]
  B -->|No| D[/Return 1 + steps of n - 3/]
```

Select **every** statement that is true about it.
