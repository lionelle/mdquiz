---
id: m05-flowchart-word-length-v2
title: Trace a word-length flowchart - v2
kind: multiple_select
points: 1
tags: [module-05, flowchart]
choices:
  - text: "For word = \"cat\", it returns \"short\"."
    correct: true
  - text: "For word = \"planet\", it returns \"medium\"."
    correct: true
  - text: "For word = \"chocolate\", it returns \"medium\"."
  - text: "It classifies a word as short, medium, or long based on its length."
    correct: true
  - text: "For word = \"\" (the empty string), it returns \"medium\"."
feedback:
  general: "The chart returns \"short\" when len(word) < 5, \"medium\" when len(word) is at least 5 but less than 9, and \"long\" otherwise. \"cat\" has length 3 (short) and \"planet\" has length 6 (medium). \"chocolate\" has length 9, which fails the len(word) < 9 test, so it returns \"long\", not \"medium\". The empty string has length 0, which is less than 5, so it returns \"short\", not \"medium\"."
---

The flowchart below describes a function that takes a string `word`.

```mermaid
flowchart TD
  A([Start: word]) --> B{"len(word) < 5?"}
  B -->|Yes| C[/Return short/]
  B -->|No| D{"len(word) < 9?"}
  D -->|Yes| E[/Return medium/]
  D -->|No| F[/Return long/]
```

Select **every** statement that is true about it.
