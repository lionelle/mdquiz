---
id: m01-flowchart-else-if-chain-v2
title: Trace an else-if chain from its flowchart - variation 2
kind: multiple_select
points: 1
tags: [module-01, flowchart]
choices:
  - text: "A parcel of exactly 5 kg is charged 7, because `kg < 5` includes 5."
  - text: "`ship(3)` returns 7, and the `kg < 20` test is never evaluated at all."
    correct: true
  - text: "Because `kg < 1` is tested before `kg < 5`, a weight of 3 is charged 3."
  - text: "For any `kg`, exactly one of the four assignments to `cost` runs."
    correct: true
  - text: "If every `else if` were changed to a plain `if`, `ship(0)` would return 15 instead of 3."
    correct: true
feedback:
  general: "Follow the No arrows: the diamonds are tried in order and the first one that answers Yes ends the chain. For 3 kg the first test fails, the second succeeds, `cost = 7` runs, and the arrow goes straight to the return - `kg < 20` is never reached. That is also why exactly one assignment runs: every Yes branch leaves the cascade. A weight of 3 is charged 7, not 3 - being tested earlier does not mean a condition catches values it is false for. The 5 kg case is the one to be careful with: `<` is **strict**, so 5 is *not* less than 5. It falls through to `kg < 20` and is charged 15. Boundary values are where range chains break, and the only reliable way to check one is to trace it rather than read it. The plain-`if` statement is worth working through: without the `else`s the tests stop being mutually exclusive, so a 0 kg parcel would set `cost = 3`, then match `kg < 5` and set 7, then match `kg < 20` and set 15, returning 15. The `else` is what makes the chain a chain."
---

This flowchart describes a C function:

```c
int ship(int kg) {
    int cost = 0;
    if (kg < 1) {
        cost = 3;
    } else if (kg < 5) {
        cost = 7;
    } else if (kg < 20) {
        cost = 15;
    } else {
        cost = 40;
    }
    return cost;
}
```

```mermaid
flowchart TD
  S([Start: kg]) --> C1{"kg < 1 ?"}
  C1 -->|Yes| P3["cost = 3"]
  C1 -->|No| C2{"kg < 5 ?"}
  C2 -->|Yes| P7["cost = 7"]
  C2 -->|No| C3{"kg < 20 ?"}
  C3 -->|Yes| P15["cost = 15"]
  C3 -->|No| P40["cost = 40"]
  P3 --> R[/"Return cost"/]
  P7 --> R
  P15 --> R
  P40 --> R
```

Select **every** true statement.
