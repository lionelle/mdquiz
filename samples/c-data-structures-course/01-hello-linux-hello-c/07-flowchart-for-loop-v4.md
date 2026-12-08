---
id: m01-flowchart-for-loop-v4
title: Trace a counting for loop from its flowchart - variation 4
kind: multiple_select
points: 1
tags: [module-01, flowchart]
choices:
  - text: "The values are added to `total` in the order 1, 2, 3, 4, 5."
  - text: "Counting down means the diamond is checked only after the body has run at least once."
  - text: "`i = i - 1` runs after the body, and the loop stops once `i` reaches 0."
    correct: true
  - text: "Changing the condition to `i > 1` would make the function return 14."
    correct: true
  - text: "The body runs 5 times, and the function returns 15."
    correct: true
feedback:
  general: "A counting-down loop has exactly the same shape as a counting-up one - only the initialization, the test and the step change. The initialization still sits above the diamond and runs once; the diamond is still checked *before* the body every time, including the first; and `i = i - 1` still sits at the bottom, after the body. Tracing it: i = 5, 4, 3, 2, 1 all pass `i > 0` and add to total (5 + 4 + 3 + 2 + 1 = 15), then i = 0 fails and the No arrow leads to the return. The order matters even though the sum does not - the values go in **descending** order, 5 first, and you would see that immediately if the body printed instead of accumulated. That distinction becomes real the moment you walk an array backwards. Tightening the test to `i > 1` drops the final pass, leaving 5 + 4 + 3 + 2 = 14. The claim about the diamond describes a *post-test* loop, where the body runs before the first check - that is a `do...while`, a different shape, and this flowchart is not it."
---

This flowchart describes a C function:

```c
int countdown_sum(void) {
    int total = 0;
    for (int i = 5; i > 0; i--) {
        total += i;
    }
    return total;
}
```

```mermaid
flowchart TD
  S([Start]) --> I["int i = 5
int total = 0"]
  I --> C{"i > 0 ?"}
  C -->|Yes| B["total = total + i"]
  B --> N["i = i - 1"]
  N --> C
  C -->|No| R[/"Return total"/]
```

Select **every** true statement.
