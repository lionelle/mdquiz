---
id: m02-flowchart-decision-v4
title: Trace a decision flowchart v4
kind: multiple_select
points: 1
tags: [module-02, flowchart]
choices:
  - text: "age = 8"
  - text: "age = 16"
    correct: true
  - text: "age = 30"
    correct: true
  - text: "age = 49"
    correct: true
  - text: "age = 50"
  - text: "age = 65"
feedback:
  general: "The chart prints `adult` when age is not less than 16 and is less than 50, i.e. 16 to 49 inclusive. 8 prints `child`; 50 and 65 print `senior`."
---

```mermaid
flowchart TD
  A([Start]) --> B[/Read age/]
  B --> C{age < 16?}
  C -->|Yes| D[/Print child/]
  C -->|No| E{age < 50?}
  E -->|Yes| F[/Print adult/]
  E -->|No| G[/Print senior/]
```

Select **every** input age for which the flowchart prints `adult`.
