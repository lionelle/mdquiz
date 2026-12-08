---
id: m12-flowchart-to-code
title: Match a flowchart to its code
kind: multiple_choice
points: 1
tags: [module-12, flowchart]
choices:
  - file: parts/m12-07-code-a.md
    correct: true
  - file: parts/m12-07-code-b.md
  - file: parts/m12-07-code-c.md
feedback:
  general: "A search function conventionally signals \"not found\" with an index of -1 (as in linear and binary search). The diamond tests `index == -1`: the Yes branch returns \"not found\", the No branch returns \"found\". The matching code keeps `index == -1` and returns \"not found\" first."
---

A search function returns `-1` when the target isn't found, and the matching index otherwise. Which function matches this flowchart, which turns that index into a message?

```mermaid
flowchart TD
  A([Start: index]) --> B{index == -1?}
  B -->|Yes| C[/Return not found/]
  B -->|No| D[/Return found/]
```
