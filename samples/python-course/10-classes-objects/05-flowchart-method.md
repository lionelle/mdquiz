---
id: m10-flowchart-method
title: Trace a method's flowchart
kind: multiple_select
points: 1
tags: [module-10, flowchart]
choices:
  - text: "For `self.temp` = 50, it returns \"cold\"."
    correct: true
  - text: "For `self.temp` = 90, it returns \"hot\"."
    correct: true
  - text: "For `self.temp` = 70, it returns \"comfortable\"."
    correct: true
  - text: "For `self.temp` = 60, it returns \"cold\"."
  - text: "The method never uses `self`."
feedback:
  general: "The chart returns \"cold\" when temp < 60, \"hot\" when temp > 80, and \"comfortable\" otherwise. So temp = 50 gives \"cold\", temp = 90 gives \"hot\", and temp = 70 gives \"comfortable\". But temp = 60 is not less than 60, so it falls through to \"comfortable\", not \"cold\". The method reads the object's own attribute through `self.temp`, so it does use `self`."
---

The flowchart below describes a method on a `Thermostat` object that reads its own `temp` attribute (`self.temp`).

```mermaid
flowchart TD
  A([Start: self.temp]) --> B{temp < 60?}
  B -->|Yes| C[/Return "cold"/]
  B -->|No| D{temp > 80?}
  D -->|Yes| E[/Return "hot"/]
  D -->|No| F[/Return "comfortable"/]
```

Select **every** statement that is true about it.
