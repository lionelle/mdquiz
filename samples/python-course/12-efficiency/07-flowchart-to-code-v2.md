---
id: m12-flowchart-to-code-v2
title: Match a flowchart to its code
kind: multiple_choice
points: 1
tags: [module-12, flowchart]
choices:
  - file: parts/m12-07v2-code-a.md
    correct: true
  - file: parts/m12-07v2-code-b.md
  - file: parts/m12-07v2-code-c.md
feedback:
  general: "This variant signals \"not found\" with any negative index, not just -1. The diamond tests `index < 0?`: the Yes branch returns \"not found\", the No branch returns \"found\". The matching code keeps `index < 0` and returns \"not found\" first. The one using `index <= 0` wrongly treats index 0 - a valid found position - as not found. The one with the right bound returns the opposite message on each branch."
---

A search function signals "not found" with **any negative index** (not just -1), and returns the matching index otherwise. Which function matches this flowchart, which turns that index into a message?

```mermaid
flowchart TD
  A([Start: index]) --> B{index < 0?}
  B -->|Yes| C[/Return not found/]
  B -->|No| D[/Return found/]
```
