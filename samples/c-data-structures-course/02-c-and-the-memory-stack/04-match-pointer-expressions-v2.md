---
id: m02-match-pointer-expressions-v2
title: Match each expression to what it evaluates to - variation 2
kind: matching
points: 1
tags: [module-02, code-reading]
pairs:
  - left: "rate"
    right: "4.5"
  - left: "&rate"
    right: "the address of rate"
  - left: "r"
    right: "the address of rate"
  - left: "*r"
    right: "4.5"
  - left: "&r"
    right: "the address of r itself"
distractors: ["a compiler error", "always 0.0"]
feedback:
  general: "Read `&` as \"the address of\" and `*` (in an expression) as \"the value at\". `rate` is the variable, so 4.5. `&rate` is where it lives. `r` was assigned `&rate`, so `r` holds that same address - `r` and `&rate` are the same value, which is the point of the assignment. `*r` follows the address back to the value, so 4.5 again. `&r` is different from all of these: `r` is itself a variable sitting in memory, so it has its own address, and that is what a pointer-to-pointer (`double **`) would store. Nothing changes because the type is `double` rather than `int` - a pointer is a pointer, and it is still 8 bytes on this platform whatever it points at. What the type *does* decide is how many bytes `*r` reads back, and how far `r + 1` would move."
---

```c
double rate = 4.5;
double *r = &rate;
```

Match each expression to what it evaluates to. Not every option on the right is used, and some are used more than once.
