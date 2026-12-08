---
id: m01-flowchart-else-if-chain-v3
title: Trace an else-if chain from its flowchart - variation 3
kind: multiple_select
points: 1
tags: [module-01, flowchart]
choices:
  - text: "A score of exactly 70 returns `'F'`, because 70 is not greater than 70."
  - text: "Reversing the chain so `score >= 70` is tested first would leave every result unchanged."
  - text: "`grade(85)` returns `'B'`, and the `score >= 70` test is never evaluated at all."
    correct: true
  - text: "`grade(90)` returns `'A'`, because the first test uses `>=` rather than `>`."
    correct: true
  - text: "For any `score`, exactly one of the four assignments to `letter` runs."
    correct: true
feedback:
  general: "Follow the No arrows: the diamonds are tried in order and the first one that answers Yes ends the chain. For 85 the first test fails, the second succeeds, `letter = 'B'` runs, and the arrow goes straight to the return - `score >= 70` is never reached. That is also why exactly one assignment runs: every Yes branch leaves the cascade. The two boundary claims are worth separating. `grade(90)` really is `'A'`, because `>=` admits the boundary value itself - that is the whole difference between `>` and `>=`. But 70 does **not** return `'F'` for the same reason: `score >= 70` is true at exactly 70, so it returns `'C'`. Order is the other thing this chain depends on completely. These conditions **overlap** - a score of 95 satisfies all three - so the chain works only because it tests the highest threshold first and stops at the first Yes. Put `score >= 70` first and every score above 70 comes back `'C'`, which is why a descending cascade must be written in descending order."
---

This flowchart describes a C function:

```c
char grade(int score) {
    char letter;
    if (score >= 90) {
        letter = 'A';
    } else if (score >= 80) {
        letter = 'B';
    } else if (score >= 70) {
        letter = 'C';
    } else {
        letter = 'F';
    }
    return letter;
}
```

```mermaid
flowchart TD
  S([Start: score]) --> C1{"score >= 90 ?"}
  C1 -->|Yes| LA["letter = 'A'"]
  C1 -->|No| C2{"score >= 80 ?"}
  C2 -->|Yes| LB["letter = 'B'"]
  C2 -->|No| C3{"score >= 70 ?"}
  C3 -->|Yes| LC["letter = 'C'"]
  C3 -->|No| LF["letter = 'F'"]
  LA --> R[/"Return letter"/]
  LB --> R
  LC --> R
  LF --> R
```

Select **every** true statement.
