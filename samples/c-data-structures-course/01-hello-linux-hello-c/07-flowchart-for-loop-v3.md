---
id: m01-flowchart-for-loop-v3
title: Trace a counting for loop from its flowchart - variation 3
kind: multiple_select
points: 1
tags: [module-01, flowchart]
choices:
  - text: "The diamond is evaluated 4 times in total, once for each pass through the body."
  - text: "The body runs 4 times, and the function returns 14."
    correct: true
  - text: "Because the loop starts at 2, the value 5 is never added to `total`."
  - text: "The initialization box runs once, before the diamond is evaluated for the first time."
    correct: true
  - text: "Changing the initialization to `int i = 1` would make the function return 15."
    correct: true
feedback:
  general: "The three parts of a `for` header map onto three different places in the flowchart. The initialization box sits *above* the diamond, so it runs once and before any test. A loop does not have to start at 1 - this one starts at 2, and the counter is just a variable like any other. Tracing it: i = 2, 3, 4, 5 all pass the test and add to total (2 + 3 + 4 + 5 = 14), then i = 6 fails and the No arrow leads to the return. The condition is `<=`, so 5 **is** included - the last value the loop reaches is the one the condition still admits, and confusing that with `<` is the classic off-by-one. Starting at 1 instead would simply add one more pass at the front, giving 15. Counting the diamond is a useful habit: it is entered once per pass **plus** one final time to discover the loop is over, so four passes means five evaluations, not four. That extra failing check is not wasted work - it is how the loop knows to stop."
---

This flowchart describes a C function:

```c
int sum_two_to_five(void) {
    int total = 0;
    for (int i = 2; i <= 5; i++) {
        total += i;
    }
    return total;
}
```

```mermaid
flowchart TD
  S([Start]) --> I["int i = 2
int total = 0"]
  I --> C{"i <= 5 ?"}
  C -->|Yes| B["total = total + i"]
  B --> N["i = i + 1"]
  N --> C
  C -->|No| R[/"Return total"/]
```

Select **every** true statement.
