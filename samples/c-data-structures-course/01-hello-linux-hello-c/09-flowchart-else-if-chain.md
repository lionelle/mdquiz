---
id: m01-flowchart-else-if-chain
title: Trace an else-if chain from its flowchart
kind: multiple_select
points: 1
tags: [module-01, flowchart]
choices:
  - text: "`fee(10)` returns 8, and the `age < 65` test is never evaluated at all."
    correct: true
  - text: "For any `age`, exactly one of the four assignments to `price` runs."
    correct: true
  - text: "If every `else if` were changed to a plain `if`, `fee(3)` would return 12 instead of 0."
    correct: true
  - text: "Because `age < 18` is tested before `age < 65`, an age of 30 is charged 8."
  - text: "`else if` could be written as `elif`, the same as in Python."
feedback:
  general: "Follow the No arrows: the diamonds are tried in order and the first one that answers Yes ends the chain. For age 10 the first test fails, the second succeeds, `price = 8` runs, and the arrow goes straight to the return - `age < 65` is never reached. That is also why exactly one assignment runs: every Yes branch leaves the cascade. Age 30 fails the first two tests and reaches `age < 65`, so it is charged 12, not 8 - being tested earlier does not mean a condition catches values it is false for. The `elif` statement is the one to remember: **C has no `elif` keyword**, only `else if`, which is literally an `else` whose body is another `if`. The plain-`if` statement is worth working through: without the `else`s the tests stop being mutually exclusive, so age 3 would set `price = 0`, then match `age < 18` and set 8, then match `age < 65` and set 12, returning 12. The `else` is what makes the chain a chain."
---

This flowchart describes a C function:

```c
int fee(int age) {
    int price = 0;
    if (age < 5) {
        price = 0;
    } else if (age < 18) {
        price = 8;
    } else if (age < 65) {
        price = 12;
    } else {
        price = 6;
    }
    return price;
}
```

```mermaid
flowchart TD
  S([Start: age]) --> C1{"age < 5 ?"}
  C1 -->|Yes| P0["price = 0"]
  C1 -->|No| C2{"age < 18 ?"}
  C2 -->|Yes| P8["price = 8"]
  C2 -->|No| C3{"age < 65 ?"}
  C3 -->|Yes| P12["price = 12"]
  C3 -->|No| P6["price = 6"]
  P0 --> R[/"Return price"/]
  P8 --> R
  P12 --> R
  P6 --> R
```

Select **every** true statement.
