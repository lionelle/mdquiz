---
id: m10-flowchart-method-v2
title: Trace a method's flowchart
kind: multiple_select
points: 1
tags: [module-10, flowchart]
choices:
  - text: "For `self.level` = 10, it returns \"low\"."
    correct: true
  - text: "For `self.level` = 90, it returns \"high\"."
    correct: true
  - text: "For `self.level` = 50, it returns \"normal\"."
    correct: true
  - text: "For `self.level` = 20, it returns \"low\"."
  - text: "The method never uses `self`."
feedback:
  general: "The chart returns \"low\" when level < 20, \"high\" when level > 80, and \"normal\" otherwise. So level = 10 gives \"low\", level = 90 gives \"high\", and level = 50 gives \"normal\". But level = 20 is not less than 20, so it falls through to \"normal\", not \"low\". The method reads the object's own attribute through `self.level`, so it does use `self`."
---

The flowchart below describes a method on a `Battery` object that reads its own `level` attribute (`self.level`).

```mermaid
flowchart TD
  A([Start: self.level]) --> B{level < 20?}
  B -->|Yes| C[/Return "low"/]
  B -->|No| D{level > 80?}
  D -->|Yes| E[/Return "high"/]
  D -->|No| F[/Return "normal"/]
```

Select **every** statement that is true about it.
