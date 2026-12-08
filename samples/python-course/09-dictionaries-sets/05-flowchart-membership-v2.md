---
id: m09-flowchart-membership-v2
title: Trace a dictionary membership flowchart
kind: multiple_select
points: 1
tags: [module-09, flowchart]
choices:
  - text: "For fruit = \"apple\", it returns 3."
    correct: true
  - text: "For fruit = \"pear\", it returns 9."
    correct: true
  - text: "For fruit = \"kiwi\", it returns -1."
    correct: true
  - text: "For fruit = \"apple\", it returns -1."
  - text: "It looks up fruit among the dictionary's values, not its keys."
feedback:
  general: "The chart checks whether fruit is a key of inventory (in checks keys, not values). \"apple\" and \"pear\" are keys, so it returns their counts (3 and 9); \"kiwi\" is not a key, so it returns -1."
---

Given `inventory = {"apple": 3, "pear": 9}`, the flowchart below describes a function that takes a `fruit`.

```mermaid
flowchart TD
  A([Start: fruit, inventory]) --> B{fruit in inventory?}
  B -->|Yes| C[/"Return inventory[fruit]"/]
  B -->|No| D[/Return -1/]
```

Select **every** statement that is true about it.
