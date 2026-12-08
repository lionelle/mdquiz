---
id: m10-flowchart-method-v4
title: Trace a method's flowchart
kind: multiple_select
points: 1
tags: [module-10, flowchart]
choices:
  - text: "For `self.score` = 40, it returns \"fail\"."
    correct: true
  - text: "For `self.score` = 95, it returns \"excellent\"."
    correct: true
  - text: "For `self.score` = 75, it returns \"pass\"."
    correct: true
  - text: "For `self.score` = 60, it returns \"fail\"."
  - text: "The method never uses `self`."
feedback:
  general: "The chart returns \"fail\" when score < 60, \"excellent\" when score > 90, and \"pass\" otherwise. So score = 40 gives \"fail\", score = 95 gives \"excellent\", and score = 75 gives \"pass\". But score = 60 is not less than 60, so it falls through to \"pass\", not \"fail\". The method reads the object's own attribute through `self.score`, so it does use `self`."
---

The flowchart below describes a method on a `Grade` object that reads its own `score` attribute (`self.score`).

```mermaid
flowchart TD
  A([Start: self.score]) --> B{score < 60?}
  B -->|Yes| C[/Return "fail"/]
  B -->|No| D{score > 90?}
  D -->|Yes| E[/Return "excellent"/]
  D -->|No| F[/Return "pass"/]
```

Select **every** statement that is true about it.
