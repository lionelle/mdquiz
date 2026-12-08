---
id: m02-match-pointer-expressions
title: Match each expression to what it evaluates to
kind: matching
points: 1
tags: [module-02, code-reading]
pairs:
  - left: "n"
    right: "42"
  - left: "&n"
    right: "the address of n"
  - left: "p"
    right: "the address of n"
  - left: "*p"
    right: "42"
  - left: "&p"
    right: "the address of p itself"
distractors: ["a compiler error", "always 0"]
feedback:
  general: "Read `&` as \"the address of\" and `*` (in an expression) as \"the value at\". `n` is the variable, so 42. `&n` is where it lives. `p` was assigned `&n`, so `p` holds that same address - `p` and `&n` are the same value, which is the point of the assignment. `*p` follows the address back to the value, so 42 again. `&p` is different from all of these: `p` is itself a variable sitting in memory, so it has its own address, and that is what a pointer-to-pointer (`int **`) would store."
---

```c
int n = 42;
int *p = &n;
```

Match each expression to what it evaluates to. Not every option on the right is used, and some are used more than once.
