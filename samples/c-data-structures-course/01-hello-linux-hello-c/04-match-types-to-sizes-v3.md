---
id: m01-match-types-to-sizes-v3
title: Match each type to how much memory it takes - variation 3
kind: matching
points: 1
tags: [module-01, theory]
pairs:
  - left: "char"
    right: "8 bits"
  - left: "short"
    right: "16 bits"
  - left: "float"
    right: "32 bits"
  - left: "double"
    right: "64 bits"
  - left: "long double"
    right: "128 bits"
distractors: ["24 bits", "48 bits"]
feedback:
  general: "Declaring a type is really declaring how much memory the variable gets. On 64-bit x86 Linux: `char` is 8 bits, `short` is 16, `float` is 32, `double` is 64, and `long double` is 128. The two floating-point sizes are the ones to fix in your head, because the naming is not a guide: `float` is the *smaller* of the two at 32 bits, and `double` is called that precisely because it is double a `float`. That is also why C's default for a literal like `3.14` is `double`, not `float` - the language would rather spend the memory than lose the precision. Note that `float` is the same width as `int`, and `double` the same width as `long`; the bits are simply interpreted differently, which is the whole point of a type. Two things to carry forward. First, these are the *usual* sizes, not guarantees - the standard sets minimums, so check with `sizeof` rather than trusting memory. Second, `long double` is the least portable of these - it is 64 bits on Apple Silicon macOS and under MSVC, identical to `double` there - so do not carry 128 around as a fact."
---

On **64-bit x86 Linux** (the environment the course uses), match each C type to the amount of memory it occupies.

Not every size on the right is used.
