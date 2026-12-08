---
id: m03-spot-the-leak
title: Which diagram shows a memory leak?
kind: multiple_choice
points: 1
tags: [module-03, diagram]
choices:
  - file: parts/m03-09-lk-b.md
    correct: true
  - file: parts/m03-09-lk-a.md
  - file: parts/m03-09-lk-c.md
feedback:
  general: "A leak is not 'memory is allocated' - it is **allocated memory that nothing can reach**. The leaking diagram has two blocks on the heap and only one pointer: `data` was pointed at 0x5f10, then reassigned to a second allocation at 0x6a20 without freeing the first. The block at 0x5f10 is still reserved, still counted against the program, and there is now no address anywhere that refers to it, so it can never be freed. That is exactly what happens when you `malloc` into a variable that already holds a pointer. The diagram with one block and one arrow reaching it is healthy: it can still be freed. The diagram with a NULL pointer and nothing on the heap has nothing allocated at all, so there is nothing to leak - a NULL pointer is not a leak, and `free(NULL)` is harmless. The tell to look for is always the same: a heap block with no arrow pointing at it."
---

Each diagram shows the stack and heap at some point in a program. Which one shows a **memory leak**?
