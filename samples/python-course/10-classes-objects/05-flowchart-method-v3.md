---
id: m10-flowchart-method-v3
title: Trace a method's flowchart
kind: multiple_select
points: 1
tags: [module-10, flowchart]
choices:
  - text: "For `self.speed` = 20, it returns \"slow\"."
    correct: true
  - text: "For `self.speed` = 90, it returns \"fast\"."
    correct: true
  - text: "For `self.speed` = 50, it returns \"moderate\"."
    correct: true
  - text: "For `self.speed` = 30, it returns \"slow\"."
  - text: "The method never uses `self`."
feedback:
  general: "The chart returns \"slow\" when speed < 30, \"fast\" when speed > 70, and \"moderate\" otherwise. So speed = 20 gives \"slow\", speed = 90 gives \"fast\", and speed = 50 gives \"moderate\". But speed = 30 is not less than 30, so it falls through to \"moderate\", not \"slow\". The method reads the object's own attribute through `self.speed`, so it does use `self`."
---

The flowchart below describes a method on a `SpeedGauge` object that reads its own `speed` attribute (`self.speed`).

```mermaid
flowchart TD
  A([Start: self.speed]) --> B{speed < 30?}
  B -->|Yes| C[/Return "slow"/]
  B -->|No| D{speed > 70?}
  D -->|Yes| E[/Return "fast"/]
  D -->|No| F[/Return "moderate"/]
```

Select **every** statement that is true about it.
