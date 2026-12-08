---
id: m12-flowchart-to-code-v4
title: Match a flowchart to its code
kind: multiple_choice
points: 1
tags: [module-12, flowchart]
choices:
  - file: parts/m12-07v4-code-a.md
    correct: true
  - file: parts/m12-07v4-code-b.md
  - file: parts/m12-07v4-code-c.md
feedback:
  general: "A search function conventionally signals \"not found\" with an index of -1 (as in linear and binary search). The diamond tests `index != -1?`: the Yes branch returns \"found\", the No branch returns \"not found\". The matching code keeps `index != -1` and returns \"found\" first. The one using `index != 0` wrongly treats index 0 - a valid found position - as not found. The one with the right condition returns the opposite message on each branch."
---

A search function returns `-1` when the target isn't found, and the matching index otherwise. Which function matches this flowchart, which phrases the check as "not equal to -1"?

```mermaid
flowchart TD
  A([Start: index]) --> B{index != -1?}
  B -->|Yes| C[/Return found/]
  B -->|No| D[/Return not found/]
```
