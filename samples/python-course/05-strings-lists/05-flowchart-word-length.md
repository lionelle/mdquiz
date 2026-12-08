---
id: m05-flowchart-word-length
title: Trace a word-length flowchart
kind: multiple_select
points: 1
tags: [module-05, flowchart]
choices:
  - text: "For word = \"hi\", it returns \"short\"."
    correct: true
  - text: "For word = \"python\", it returns \"medium\"."
    correct: true
  - text: "For word = \"computer\", it returns \"medium\"."
  - text: "It classifies a word as short, medium, or long based on its length."
    correct: true
  - text: "For word = \"\" (the empty string), it returns \"medium\"."
feedback:
  general: "The chart returns \"short\" when len(word) < 4, \"medium\" when len(word) is at least 4 but less than 8, and \"long\" otherwise. \"hi\" has length 2 (short) and \"python\" has length 6 (medium). \"computer\" has length 8, which fails the len(word) < 8 test, so it returns \"long\", not \"medium\". The empty string has length 0, which is less than 4, so it returns \"short\", not \"medium\"."
---

The flowchart below describes a function that takes a string `word`.

```mermaid
flowchart TD
  A([Start: word]) --> B{"len(word) < 4?"}
  B -->|Yes| C[/Return short/]
  B -->|No| D{"len(word) < 8?"}
  D -->|Yes| E[/Return medium/]
  D -->|No| F[/Return long/]
```

Select **every** statement that is true about it.
