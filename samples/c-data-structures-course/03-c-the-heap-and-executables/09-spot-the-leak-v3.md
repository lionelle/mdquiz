---
id: m03-spot-the-leak-v3
title: Which diagram shows a memory leak? - variation 3
kind: multiple_choice
points: 1
tags: [module-03, diagram]
choices:
  - file: parts/m03-09-lk-v3-a.md
  - file: parts/m03-09-lk-v3-b.md
    correct: true
  - file: parts/m03-09-lk-v3-c.md
feedback:
  general: "A leak is not 'memory is allocated' - it is **allocated memory that nothing can reach**. All three diagrams show the same 50-int block, and what differs is who can still find it. The leaking one is the diagram with no arrow reaching the block at all: `build` has returned, so its frame and its local `tmp` are gone, and `main`'s `result` is still `NULL` - the address was never handed back. The block is reserved, unreachable and unfreeable, which is exactly what happens when a function allocates and then forgets to return the pointer (or returns down a path that skips it). The diagram in which `build`'s frame is still on the stack is **not** a leak, and this is the distinction worth being careful about: `build` has not returned yet, so `tmp` still holds the address and the block is perfectly reachable. It is only a leak once that frame is popped, so a diagram taken mid-call cannot show one. The diagram where `result` holds the address is the healthy outcome - the pointer made it back, so `main` can use the block and free it. The tell is always the same: a heap block with **no arrow arriving at it from any live frame**."
---

Each diagram shows the stack and heap at some point in a program. Which one shows a **memory leak**?
