---
id: m01-flowchart-to-code-v4
title: Match flowchart to its code - variation 4
kind: multiple_choice
points: 1
tags: [module-01, flowchart]
choices:
  - file: parts/m01-07v4-code-a.md
    correct: true
  - file: parts/m01-07v4-code-b.md
  - file: parts/m01-07v4-code-c.md
feedback:
  general: "The chart computes commission as sales * 0.05, adds it to sales to get total, then prints total. The code that follows those steps in order gives total 210.0 for sales 200."
---

Which code matches this flowchart?

```mermaid
flowchart TD
  A([Start]) --> B[sales = 200]
  B --> C[commission = sales * 0.05]
  C --> D[total = sales + commission]
  D --> E[/Print total/]
  E --> F([End])
```
