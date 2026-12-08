---
id: m05-flowchart-word-length-v3
title: Trace a word-length flowchart - v3
kind: multiple_select
points: 1
tags: [module-05, flowchart]
choices:
  - text: "For word = \"hi\", it returns \"short\"."
    correct: true
  - text: "For word = \"lamp\", it returns \"medium\"."
    correct: true
  - text: "For word = \"purple\", it returns \"medium\"."
  - text: "It classifies a word as short, medium, or long based on its length."
    correct: true
  - text: "For word = \"\" (the empty string), it returns \"long\"."
feedback:
  general: "The chart returns \"short\" when len(word) < 3, \"medium\" when len(word) is at least 3 but less than 6, and \"long\" otherwise. \"hi\" has length 2 (short) and \"lamp\" has length 4 (medium). \"purple\" has length 6, which fails the len(word) < 6 test, so it returns \"long\", not \"medium\". The empty string has length 0, which is less than 3, so it returns \"short\", not \"long\"."
---

The flowchart below describes a function that takes a string `word`.

```mermaid
flowchart TD
  A([Start: word]) --> B{"len(word) < 3?"}
  B -->|Yes| C[/Return short/]
  B -->|No| D{"len(word) < 6?"}
  D -->|Yes| E[/Return medium/]
  D -->|No| F[/Return long/]
```

Select **every** statement that is true about it.
