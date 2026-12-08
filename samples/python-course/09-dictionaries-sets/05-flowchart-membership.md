---
id: m09-flowchart-membership
title: Trace a dictionary membership flowchart
kind: multiple_select
points: 1
tags: [module-09, flowchart]
choices:
  - text: "For name = \"alice\", it returns 90."
    correct: true
  - text: "For name = \"bob\", it returns 75."
    correct: true
  - text: "For name = \"carol\", it returns -1."
    correct: true
  - text: "For name = \"alice\", it returns -1."
  - text: "It looks up name among the dictionary's values, not its keys."
feedback:
  general: "The chart checks whether name is a key of scores (in checks keys, not values). \"alice\" and \"bob\" are keys, so it returns their scores (90 and 75); \"carol\" is not a key, so it returns -1."
---

Given `scores = {"alice": 90, "bob": 75}`, the flowchart below describes a function that takes a `name`.

```mermaid
flowchart TD
  A([Start: name, scores]) --> B{name in scores?}
  B -->|Yes| C[/"Return scores[name]"/]
  B -->|No| D[/Return -1/]
```

Select **every** statement that is true about it.
