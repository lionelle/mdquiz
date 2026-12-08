---
id: m01-match-types-to-sizes-v2
title: Match each type to how much memory it takes - variation 2
kind: matching
points: 1
tags: [module-01, theory]
pairs:
  - left: "char"
    right: "1 byte"
  - left: "short"
    right: "2 bytes"
  - left: "int"
    right: "4 bytes"
  - left: "long"
    right: "8 bytes"
  - left: "long double"
    right: "16 bytes"
distractors: ["3 bytes", "6 bytes"]
feedback:
  general: "Declaring a type is really declaring how much memory the variable gets, which is why these sizes matter. On 64-bit x86 Linux: `char` is 1 byte - it is *defined* to be 1, because a byte is whatever a `char` occupies and it is the smallest addressable unit - then `short` is 2, `int` is 4, `long` is 8, and `long double` is 16. Multiply by 8 to get the bit widths you may have seen written elsewhere: 8, 16, 32, 64 and 128. Two things to carry forward. First, these are the *usual* sizes, not guarantees - the standard sets minimums, and on a 32-bit or embedded processor several of them change. Check with `sizeof` rather than trusting memory. Second, `long double` is the least portable of these - it is 8 bytes on Apple Silicon macOS and under MSVC, identical to `double` there - so do not carry 16 around as a fact. When a size must be exact, `stdint.h` gives you types that say so: `int64_t` is 8 bytes everywhere, whatever the processor."
---

On **64-bit x86 Linux** (the environment the course uses), match each C type to the number of **bytes** it occupies.

Not every size on the right is used.
