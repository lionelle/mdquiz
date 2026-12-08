---
id: m03-theory-malloc-vs-calloc-v3
title: malloc, calloc and free - variation 3
kind: multiple_select
points: 1
tags: [module-03, theory]
choices:
  - text: "`malloc` zeroes the block before returning it, so a freshly allocated array reads as all 0."
  - text: "Both `malloc` and `calloc` return `void *`, which is assigned into a pointer of the right type."
    correct: true
  - text: "`sizeof` inside `malloc(n * sizeof(int))` is evaluated by the compiler, not at run time."
    correct: true
  - text: "`calloc` costs more than `malloc` for the same number of bytes, because it also writes the zeros."
    correct: true
  - text: "Passing a pointer that did not come from `malloc` to `free` is safe, and simply does nothing."
feedback:
  general: "`void *` is C's \"address of something unspecified\", and both allocators return it because neither has any idea what you intend to store - the type comes from the variable you assign it into. `sizeof` is an **operator** resolved at compile time, so `n * sizeof(int)` costs a single multiply at run time and nothing more; that is why using it instead of the literal 4 is free as well as portable. And `calloc` genuinely is the slower of the two for the same request: it does everything `malloc` does and then writes zeros over the whole block, so reach for it when you actually want the zeros rather than as a default. The two false statements are both dangerous. `malloc` does **not** clean the memory it hands back - whatever the previous occupant left is still there, so reading a freshly malloc'd array before writing to it gives you garbage that may well *look* like zeros on a small test and then not. And `free` may only be given a pointer that came from `malloc`, `calloc` or `realloc`, or `NULL`. Handing it the address of a local variable, or a pointer you have advanced with `p++`, is undefined behavior - typically a corrupted allocator and a crash somewhere unrelated later."
---

Select **every** true statement.
