---
id: m03-spot-the-leak-v2
title: Which diagram shows a memory leak? - variation 2
kind: multiple_choice
points: 1
tags: [module-03, diagram]
choices:
  - file: parts/m03-09-lk-v2-a.md
  - file: parts/m03-09-lk-v2-b.md
  - file: parts/m03-09-lk-v2-c.md
    correct: true
feedback:
  general: "A leak is not 'memory is allocated' - it is **allocated memory that nothing can reach**. The leaking diagram has two blocks on the heap and one pointer, and the pointer is aimed at the *second* one: `head` was pointed at 0x3b10, then reassigned to 0x4c80 without freeing the first. The node at 0x3b10 is still reserved, still counted against the program, and nothing anywhere refers to it, so it can never be freed. That is what happens when you `malloc` into a variable that already holds a pointer. The diagram with three chained nodes is **not** a leak, which is the useful thing to notice here: only `head` is on the stack, but the other two blocks are reachable by following the arrows from it, and a reachable block can always be freed - you walk the chain. Reachability is the test, not how many stack pointers there are. The diagram with two stack pointers at one node is not a leak either; it is aliasing, and the risk there is the opposite one, freeing the same block twice. The tell for a leak is always the same: a heap block with **no arrow arriving at it from anywhere**."
---

Each diagram shows the stack and heap at some point in a program. Which one shows a **memory leak**?
