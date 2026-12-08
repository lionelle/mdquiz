---
id: m02-flowchart-decision-v3
title: Trace a decision flowchart v3
kind: multiple_select
points: 1
tags: [module-02, flowchart]
choices:
  - text: "age = 5"
  - text: "age = 10"
    correct: true
  - text: "age = 45"
    correct: true
  - text: "age = 69"
    correct: true
  - text: "age = 70"
  - text: "age = 90"
feedback:
  general: "The chart prints `adult` when age is not less than 10 and is less than 70, i.e. 10 to 69 inclusive. 5 prints `child`; 70 and 90 print `senior`."
---

```mermaid
flowchart TD
  A([Start]) --> B[/Read age/]
  B --> C{age < 10?}
  C -->|Yes| D[/Print child/]
  C -->|No| E{age < 70?}
  E -->|Yes| F[/Print adult/]
  E -->|No| G[/Print senior/]
```

Select **every** input age for which the flowchart prints `adult`.
