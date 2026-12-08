---
id: m02-match-pointer-expressions-v4
title: Match each expression to what it evaluates to - variation 4
kind: matching
points: 1
tags: [module-02, code-reading]
pairs:
  - left: "k"
    right: "17"
  - left: "*pk"
    right: "17"
  - left: "**pp"
    right: "17"
  - left: "pk"
    right: "the address of k"
  - left: "pp"
    right: "the address of pk"
distractors: ["a compiler error", "always 0"]
feedback:
  general: "There are three variables here and only one 17. `k` holds it; `pk` holds the address of `k`; and `pp` holds the address of `pk`. Each `*` follows one arrow back, so `*pk` reaches the 17 in one hop and `**pp` reaches it in two - `*pp` on its own would give you `pk`, an address, which is why the second star is needed. Working outward instead of inward is the reliable way to read these: `pp` points to a pointer, that pointer points to an `int`, and only the `int` is a number you would print with `%d`. Note that `pk` and `pp` hold **different** addresses - `pp` is not another name for `pk`, it is a pointer *at* `pk` - even though both are 8 bytes and both would print as a hexadecimal address. A pointer-to-pointer looks exotic, but you have already seen why it is needed: it is exactly what you pass when a function has to change the caller's *pointer*, the way `insert` has to be able to move a list's `head`."
---

```c
int k = 17;
int *pk = &k;
int **pp = &pk;
```

Match each expression to what it evaluates to. Not every option on the right is used, and some are used more than once.
