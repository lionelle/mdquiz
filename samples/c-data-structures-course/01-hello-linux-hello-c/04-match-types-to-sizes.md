---
id: m01-match-types-to-sizes
title: Match each type to how much memory it takes
kind: matching
points: 1
tags: [module-01, theory]
pairs:
  - left: "char"
    right: "8 bits"
  - left: "short"
    right: "16 bits"
  - left: "int"
    right: "32 bits"
  - left: "long"
    right: "64 bits"
  - left: "long double"
    right: "128 bits"
distractors: ["24 bits", "48 bits"]
feedback:
  general: "Declaring a type is really declaring how much memory the variable gets, which is why these sizes matter. On 64-bit x86 Linux: `char` is 8 bits (one byte, the smallest addressable unit), `short` is 16, `int` is 32, `long` is 64, and `long double` is 128. Two things to carry forward. First, these are the *usual* sizes, not guarantees - the standard sets minimums, and on a 32-bit or embedded processor several of them change. Check with `sizeof` rather than trusting memory. Second, `long double` is the least portable of these - it is 64 bits on Apple Silicon macOS and under MSVC, identical to `double` there - so do not carry 128 around as a fact. When a size must be exact, `stdint.h` gives you types that say so: `int64_t` is 64 bits everywhere, whatever the processor."
---

On **64-bit x86 Linux** (the environment the course uses), match each C type to the amount of memory it occupies.

Not every size on the right is used.
