---
id: m02-match-pointer-expressions-v3
title: Match each expression to what it evaluates to - variation 3
kind: matching
points: 1
tags: [module-02, code-reading]
pairs:
  - left: "c"
    right: "'Q'"
  - left: "&c"
    right: "the address of c"
  - left: "cp"
    right: "the address of c"
  - left: "*cp"
    right: "'Q'"
  - left: "&cp"
    right: "the address of cp itself"
distractors: ["a compiler error", "'R'"]
feedback:
  general: "Read `&` as \"the address of\" and `*` (in an expression) as \"the value at\". `c` is the variable, so `'Q'`. `&c` is where it lives. `cp` was assigned `&c`, so `cp` holds that same address - `cp` and `&c` are the same value, which is the point of the assignment. `*cp` follows the address back to the value, so `'Q'` again. `&cp` is different from all of these: `cp` is itself a variable sitting in memory, so it has its own address, and that is what a pointer-to-pointer (`char **`) would store. The sizes are where `char` gets interesting. `c` occupies **one** byte, but `cp` still occupies **eight** - a pointer is the size of an address, not the size of what it points at. That is worth holding on to, because a `char *` is the type C uses for strings, and it is easy to start thinking of it as \"a small thing\"."
---

```c
char c = 'Q';
char *cp = &c;
```

Match each expression to what it evaluates to. Not every option on the right is used, and some are used more than once.
