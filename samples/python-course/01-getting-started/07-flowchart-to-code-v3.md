---
id: m01-flowchart-to-code-v3
title: Match flowchart to its code - variation 3
kind: multiple_choice
points: 1
tags: [module-01, flowchart]
choices:
  - file: parts/m01-07v3-code-a.md
    correct: true
  - file: parts/m01-07v3-code-b.md
  - file: parts/m01-07v3-code-c.md
feedback:
  general: "The chart computes discount as price * 0.25, subtracts it from price to get total, then prints total. The code that follows those steps in order gives total 37.5 for price 50."
---

Which code matches this flowchart?

```mermaid
flowchart TD
  A([Start]) --> B[price = 50]
  B --> C[discount = price * 0.25]
  C --> D[total = price - discount]
  D --> E[/Print total/]
  E --> F([End])
```
