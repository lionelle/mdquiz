---
id: m01-flowchart-for-loop-v2
title: Trace a counting for loop from its flowchart - variation 2
kind: multiple_select
points: 1
tags: [module-01, flowchart]
choices:
  - text: "The increment `i = i + 1` happens *before* the body, so the first value added to `total` is 2."
  - text: "The body runs 4 times, and the function returns 10."
    correct: true
  - text: "Changing the condition to `i < 4` would leave the returned value unchanged."
  - text: "`int i = 1` runs exactly once, no matter how many times the loop repeats."
    correct: true
  - text: "The diamond is evaluated 5 times in total: four that answer Yes and one that answers No."
    correct: true
feedback:
  general: "The three parts of a `for` header map onto three different places in the flowchart, and that is the whole point of drawing it. The initialization `int i = 1` sits *above* the diamond, so it runs once. The condition is the diamond, checked *before* the body every single time - including the very first. The increment sits at the **bottom** of the loop, after the body, feeding back into the diamond, which is why the first value added is 1 and not 2. Tracing it: i = 1, 2, 3, 4 all pass and add to total (1 + 2 + 3 + 4 = 10), then i = 5 fails and the arrow marked No leads to the return. Counting the diamond is a useful habit: it is entered once per pass plus one final time to discover the loop is over, so four passes means five evaluations. And `i < 4` is not the same condition - it would stop one pass earlier and return 6, which is exactly the off-by-one that `<` versus `<=` causes."
---

This flowchart describes a C function:

```c
int sum_to_four(void) {
    int total = 0;
    for (int i = 1; i <= 4; i++) {
        total += i;
    }
    return total;
}
```

```mermaid
flowchart TD
  S([Start]) --> I["int i = 1
int total = 0"]
  I --> C{"i <= 4 ?"}
  C -->|Yes| B["total = total + i"]
  B --> N["i = i + 1"]
  N --> C
  C -->|No| R[/"Return total"/]
```

Select **every** true statement.
