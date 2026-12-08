---
id: m01-flowchart-for-loop
title: Trace a counting for loop from its flowchart
kind: multiple_select
points: 1
tags: [module-01, flowchart]
choices:
  - text: "`i = i + 1` happens *after* the body runs, and before the condition is checked again."
    correct: true
  - text: "The body runs 3 times, and the function returns 6."
    correct: true
  - text: "`int i = 1` runs exactly once, no matter how many times the loop repeats."
    correct: true
  - text: "If the condition were `i <= 0` instead, the body would run once before the loop stopped."
  - text: "The diamond is checked only after the body has run at least once."
feedback:
  general: "The three parts of a `for` header map onto three different places in the flowchart, and that is the whole point of drawing it. The initialization `int i = 1` sits *above* the diamond, so it runs once. The condition is the diamond, and it is checked *before* the body every single time - including the very first time. The increment sits at the bottom of the loop, after the body, feeding back into the diamond. Tracing it: i = 1, 2, 3 all pass the test and add to total (1 + 2 + 3 = 6), then i = 4 fails and the arrow marked No leads to the return. The two false statements describe a *post-test* loop, where the body runs before the first check - that is a `do...while`, a different shape, and this flowchart is not it. With `i <= 0` the first check fails immediately and the body runs zero times."
---

This flowchart describes a C function:

```c
int sum_to_three(void) {
    int total = 0;
    for (int i = 1; i <= 3; i++) {
        total += i;
    }
    return total;
}
```

```mermaid
flowchart TD
  S([Start]) --> I["int i = 1
int total = 0"]
  I --> C{"i <= 3 ?"}
  C -->|Yes| B["total = total + i"]
  B --> N["i = i + 1"]
  N --> C
  C -->|No| R[/"Return total"/]
```

Select **every** true statement.
