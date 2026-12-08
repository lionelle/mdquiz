---
id: m03-theory-malloc-vs-calloc-v4
title: malloc, calloc and free - variation 4
kind: multiple_select
points: 1
tags: [module-03, theory]
choices:
  - text: "`free` must be called by the same function that called `malloc`."
  - text: "Using a block after it has been freed is undefined behavior, even though it often appears to work."
    correct: true
  - text: "A program that allocates and never frees still exits cleanly, because the OS reclaims everything on exit."
    correct: true
  - text: "`calloc` sets the memory it hands back to zero."
    correct: true
  - text: "Two consecutive calls to `malloc` are guaranteed to return adjacent blocks."
feedback:
  general: "Use-after-free is the subtlest bug in this module, because the memory is usually still readable and still holds the old bytes - the allocator has simply marked it available. Your program keeps working until something else allocates and overwrites it, at which point the failure appears somewhere with no obvious connection to the real mistake. It is undefined behavior from the moment of the `free`, not from the moment the values change. The exit statement is true and worth being precise about: the OS reclaims a process's entire address space when it terminates, so a leaky program does exit cleanly and a small leak in a short program harms nothing measurable. That is why leaks survive testing - and why it stops being true for anything long-running. The two false statements: `free` needs only the pointer, so allocating in a builder and freeing in the caller is a normal and often necessary shape, since a function that returns heap memory obviously cannot free it first. And the allocator makes **no** promise about placement - blocks may be anywhere, in any order, with gaps between them. Pointer arithmetic is only meaningful *within* a single block, which is precisely why an array has to be one allocation rather than several."
---

Select **every** true statement.
