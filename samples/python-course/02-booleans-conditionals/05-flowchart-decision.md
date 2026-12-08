---
id: m02-flowchart-decision
title: Trace a decision flowchart
kind: multiple_select
points: 1
tags: [module-02, flowchart]
choices:
  - text: "age = 12"
  - text: "age = 13"
    correct: true
  - text: "age = 40"
    correct: true
  - text: "age = 64"
    correct: true
  - text: "age = 65"
  - text: "age = 70"
feedback:
  general: "The chart prints `adult` when age is not less than 13 and is less than 65, i.e. 13 to 64 inclusive. 12 prints `child`; 65 and 70 print `senior`."
---

```mermaid
flowchart TD
  A([Start]) --> B[/Read age/]
  B --> C{age < 13?}
  C -->|Yes| D[/Print child/]
  C -->|No| E{age < 65?}
  E -->|Yes| F[/Print adult/]
  E -->|No| G[/Print senior/]
```

Select **every** input age for which the flowchart prints `adult`.
