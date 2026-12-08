---
id: m03-theory-malloc-vs-calloc
title: malloc, calloc and free
kind: multiple_select
points: 1
tags: [module-03, theory]
choices:
  - text: "Memory from `malloc` has undefined contents - reading it before writing gives you whatever happened to be there."
    correct: true
  - text: "`calloc` sets the memory it hands back to zero."
    correct: true
  - text: "`free` may be called from a different function than the one that called `malloc`."
    correct: true
  - text: "`calloc` is generally the faster of the two, so it is the sensible default."
  - text: "`malloc` returns the memory itself, so no pointer is involved."
feedback:
  general: "`malloc` reserves bytes and hands back a pointer; it does not clean them. Whatever the previous occupant left is still there, so assuming zeros is a real and common bug. `calloc` does zero its block, which is convenient but costs the extra pass - so it is **slower**, not faster, and the sensible default is `malloc` unless you genuinely need the zeros. `free` only needs the pointer, not the function that created it: allocating in a builder and freeing in the caller is a normal shape, and it is why you should decide where the `free` goes at the moment you write the `malloc`. Thinking `malloc` hands back the memory itself misreads the return type: both return `void *`, an address, which you then use as your pointer."
---

Select **every** true statement.
