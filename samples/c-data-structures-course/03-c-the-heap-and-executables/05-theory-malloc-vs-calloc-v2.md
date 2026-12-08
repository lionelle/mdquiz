---
id: m03-theory-malloc-vs-calloc-v2
title: malloc, calloc and free - variation 2
kind: multiple_select
points: 1
tags: [module-03, theory]
choices:
  - text: "`calloc(n, size)` takes the count and the element size as two separate arguments."
    correct: true
  - text: "`free(NULL)` is a crash, so a pointer must always be checked before freeing it."
  - text: "`free` takes only the pointer - the allocator already recorded how many bytes the block holds."
    correct: true
  - text: "The value `malloc` returns should be checked against `NULL` before the block is used."
    correct: true
  - text: "Once a block is freed, the pointer variable is automatically set to `NULL`."
feedback:
  general: "The three allocation functions differ in their interfaces, and the differences are all deliberate. `calloc` takes **two** arguments - `calloc(n, sizeof(int))` rather than `calloc(n * sizeof(int))` - which lets it check the multiplication for overflow, a small safety win over `malloc`. `free` is the one worth being precise about: it takes **only** the pointer, with no size argument, because the allocator wrote the block's size into its own bookkeeping when it handed the memory out. That is also why you must give back exactly the pointer `malloc` returned - hand it one you have advanced with `p++` and it looks in the wrong place for that bookkeeping. And checking `malloc` against `NULL` before use is the habit this course asks for; a failed allocation that goes unchecked turns into a null-pointer dereference at some later, less obvious line. The two false statements are worth pinning down. `free(NULL)` is explicitly defined to do **nothing** - it is safe, which is exactly why setting a pointer to `NULL` after freeing it is a cheap way to make an accidental double-free harmless. And nothing sets your pointer to `NULL` for you: after `free(p)`, `p` still holds the old address and is now dangling. If you want it `NULL`, write `p = NULL;` yourself."
---

Select **every** true statement.
