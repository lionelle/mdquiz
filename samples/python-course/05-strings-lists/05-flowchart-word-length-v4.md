---
id: m05-flowchart-word-length-v4
title: Trace a word-length flowchart - v4
kind: multiple_select
points: 1
tags: [module-05, flowchart]
choices:
  - text: "For word = \"kiwi\", it returns \"short\"."
    correct: true
  - text: "For word = \"picture\", it returns \"medium\"."
    correct: true
  - text: "For word = \"strawberry\", it returns \"medium\"."
  - text: "It classifies a word as short, medium, or long based on its length."
    correct: true
  - text: "For word = \"\" (the empty string), it returns \"long\"."
feedback:
  general: "The chart returns \"short\" when len(word) < 6, \"medium\" when len(word) is at least 6 but less than 10, and \"long\" otherwise. \"kiwi\" has length 4 (short) and \"picture\" has length 7 (medium). \"strawberry\" has length 10, which fails the len(word) < 10 test, so it returns \"long\", not \"medium\". The empty string has length 0, which is less than 6, so it returns \"short\", not \"long\"."
---

The flowchart below describes a function that takes a string `word`.

```mermaid
flowchart TD
  A([Start: word]) --> B{"len(word) < 6?"}
  B -->|Yes| C[/Return short/]
  B -->|No| D{"len(word) < 10?"}
  D -->|Yes| E[/Return medium/]
  D -->|No| F[/Return long/]
```

Select **every** statement that is true about it.
