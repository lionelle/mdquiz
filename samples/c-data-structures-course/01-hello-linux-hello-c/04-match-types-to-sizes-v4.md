---
id: m01-match-types-to-sizes-v4
title: Match each type to how much memory it takes - variation 4
kind: matching
points: 1
tags: [module-01, theory]
pairs:
  - left: "sizeof(char)"
    right: "1"
  - left: "sizeof(short)"
    right: "2"
  - left: "sizeof(float)"
    right: "4"
  - left: "sizeof(double)"
    right: "8"
  - left: "sizeof(long double)"
    right: "16"
distractors: ["12", "32"]
feedback:
  general: "`sizeof` reports a size in **bytes**, not bits, and it is the answer to \"how big is this really?\" on the machine you are actually compiling for. On 64-bit x86 Linux it gives 1 for `char`, 2 for `short`, 4 for `float`, 8 for `double` and 16 for `long double`. `sizeof(char)` is 1 by definition - the standard defines a byte as the size of a `char` - so that one is 1 on every conforming implementation, everywhere. The others are not guaranteed, which is exactly why you should use `sizeof` rather than a number you memorised: writing `malloc(n * sizeof(int))` keeps working when the code moves to a machine where `int` is a different width, and `malloc(n * 4)` does not. Note that `sizeof` is an **operator**, not a function - it is evaluated by the compiler, so it costs nothing at run time - and it yields a `size_t`, which is why `printf` needs `%zu` rather than `%d` to print it."
---

On **64-bit x86 Linux** (the environment the course uses), match each `sizeof` expression to the value it evaluates to.

Not every value on the right is used.
