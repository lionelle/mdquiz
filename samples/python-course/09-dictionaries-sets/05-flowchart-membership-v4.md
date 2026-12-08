---
id: m09-flowchart-membership-v4
title: Trace a dictionary membership flowchart
kind: multiple_select
points: 1
tags: [module-09, flowchart]
choices:
  - text: "For drink = \"tea\", it returns 4."
    correct: true
  - text: "For drink = \"cocoa\", it returns 6."
    correct: true
  - text: "For drink = \"milk\", it returns -1."
    correct: true
  - text: "For drink = \"cocoa\", it returns -1."
  - text: "It looks up drink among the dictionary's values, not its keys."
feedback:
  general: "The chart checks whether drink is a key of prices (in checks keys, not values). \"tea\" and \"cocoa\" are keys, so it returns their prices (4 and 6); \"milk\" is not a key, so it returns -1."
---

Given `prices = {"tea": 4, "cocoa": 6}`, the flowchart below describes a function that takes a `drink`.

```mermaid
flowchart TD
  A([Start: drink, prices]) --> B{drink in prices?}
  B -->|Yes| C[/"Return prices[drink]"/]
  B -->|No| D[/Return -1/]
```

Select **every** statement that is true about it.
