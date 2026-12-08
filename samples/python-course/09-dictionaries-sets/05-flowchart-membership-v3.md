---
id: m09-flowchart-membership-v3
title: Trace a dictionary membership flowchart
kind: multiple_select
points: 1
tags: [module-09, flowchart]
choices:
  - text: "For person = \"tom\", it returns 21."
    correct: true
  - text: "For person = \"meg\", it returns 34."
    correct: true
  - text: "For person = \"sam\", it returns -1."
    correct: true
  - text: "For person = \"tom\", it returns -1."
  - text: "It looks up person among the dictionary's values, not its keys."
feedback:
  general: "The chart checks whether person is a key of ages (in checks keys, not values). \"tom\" and \"meg\" are keys, so it returns their ages (21 and 34); \"sam\" is not a key, so it returns -1."
---

Given `ages = {"tom": 21, "meg": 34}`, the flowchart below describes a function that takes a `person`.

```mermaid
flowchart TD
  A([Start: person, ages]) --> B{person in ages?}
  B -->|Yes| C[/"Return ages[person]"/]
  B -->|No| D[/Return -1/]
```

Select **every** statement that is true about it.
