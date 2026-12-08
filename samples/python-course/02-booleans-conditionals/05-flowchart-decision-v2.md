---
id: m02-flowchart-decision-v2
title: Trace a decision flowchart v2
kind: multiple_select
points: 1
tags: [module-02, flowchart]
choices:
  - text: "age = 10"
  - text: "age = 18"
    correct: true
  - text: "age = 35"
    correct: true
  - text: "age = 59"
    correct: true
  - text: "age = 60"
  - text: "age = 75"
feedback:
  general: "The chart prints `adult` when age is not less than 18 and is less than 60, i.e. 18 to 59 inclusive. 10 prints `child`; 60 and 75 print `senior`."
---

```mermaid
flowchart TD
  A([Start]) --> B[/Read age/]
  B --> C{age < 18?}
  C -->|Yes| D[/Print child/]
  C -->|No| E{age < 60?}
  E -->|Yes| F[/Print adult/]
  E -->|No| G[/Print senior/]
```

Select **every** input age for which the flowchart prints `adult`.
