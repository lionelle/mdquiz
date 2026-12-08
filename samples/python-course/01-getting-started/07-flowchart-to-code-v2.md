---
id: m01-flowchart-to-code-v2
title: Match flowchart to its code - variation 2
kind: multiple_choice
points: 1
tags: [module-01, flowchart]
choices:
  - file: parts/m01-07v2-code-a.md
    correct: true
  - file: parts/m01-07v2-code-b.md
  - file: parts/m01-07v2-code-c.md
feedback:
  general: "The chart computes tip as bill * 0.2, adds it to bill to get total, then prints total. The code that follows those steps in order gives total 48.0 for bill 40."
---

Which code matches this flowchart?

```mermaid
flowchart TD
  A([Start]) --> B[bill = 40]
  B --> C[tip = bill * 0.2]
  C --> D[total = bill + tip]
  D --> E[/Print total/]
  E --> F([End])
```
