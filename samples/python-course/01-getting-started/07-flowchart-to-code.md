---
id: m01-flowchart-to-code
title: Match flowchart to its code
kind: multiple_choice
points: 1
tags: [module-01, flowchart]
choices:
  - file: parts/m01-07-code-a.md
    correct: true
  - file: parts/m01-07-code-b.md
  - file: parts/m01-07-code-c.md
feedback:
  general: "The chart computes tax as price * 0.1, adds it to price to get total, then prints total. The code that follows those steps in order gives total 22.0 for price 20."
---

Which code matches this flowchart?

```mermaid
flowchart TD
  A([Start]) --> B[price = 20]
  B --> C[tax = price * 0.1]
  C --> D[total = price + tax]
  D --> E[/Print total/]
  E --> F([End])
```
