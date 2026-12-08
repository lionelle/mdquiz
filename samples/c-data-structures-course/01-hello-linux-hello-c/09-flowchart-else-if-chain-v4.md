---
id: m01-flowchart-else-if-chain-v4
title: Trace an else-if chain from its flowchart - variation 4
kind: multiple_select
points: 1
tags: [module-01, flowchart]
choices:
  - text: "The three tests could be written in any order without changing any result, because they cover different ranges."
  - text: "`advice(30)` returns 2, and the `temp > 15` test is never evaluated at all."
    correct: true
  - text: "C provides an `elif` keyword that shortens `else if`."
  - text: "`advice(15)` returns 0, because 15 is not greater than 15."
    correct: true
  - text: "If every `else if` were changed to a plain `if`, `advice(40)` would return 1 instead of 3."
    correct: true
feedback:
  general: "Follow the No arrows: the diamonds are tried in order and the first one that answers Yes ends the chain. For 30 the first test fails, the second succeeds, `level = 2` runs, and the arrow goes straight to the return - `temp > 15` is never reached. At exactly 15 all three tests fail, because `>` is **strict** and 15 is not greater than 15, so the final `else` runs and the answer is 0. The order claim is the important false one. These ranges do *not* partition the input - they **overlap**, since a temperature of 40 satisfies all three tests. The chain gives the right answer only because it tries the highest threshold first and stops at the first Yes, so reordering it would change almost every result. The plain-`if` case shows the same thing from the other side: without the `else`s nothing stops after a match, so 40 sets `level = 3`, then 2, then 1, and the last assignment wins - returning 1. Finally, **C has no `elif` keyword**, only `else if`, which is literally an `else` whose body is another `if`."
---

This flowchart describes a C function:

```c
int advice(int temp) {
    int level = 0;
    if (temp > 35) {
        level = 3;
    } else if (temp > 25) {
        level = 2;
    } else if (temp > 15) {
        level = 1;
    } else {
        level = 0;
    }
    return level;
}
```

```mermaid
flowchart TD
  S([Start: temp]) --> C1{"temp > 35 ?"}
  C1 -->|Yes| L3["level = 3"]
  C1 -->|No| C2{"temp > 25 ?"}
  C2 -->|Yes| L2["level = 2"]
  C2 -->|No| C3{"temp > 15 ?"}
  C3 -->|Yes| L1["level = 1"]
  C3 -->|No| L0["level = 0"]
  L3 --> R[/"Return level"/]
  L2 --> R
  L1 --> R
  L0 --> R
```

Select **every** true statement.
