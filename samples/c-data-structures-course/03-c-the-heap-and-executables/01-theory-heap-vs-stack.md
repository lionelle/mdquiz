---
id: m03-theory-heap-vs-stack
title: The heap compared to the stack
kind: multiple_select
points: 1
tags: [module-03, theory]
choices:
  - text: "Heap memory stays allocated after the function that requested it returns."
    correct: true
  - text: "The size of a heap allocation can be decided while the program is running."
    correct: true
  - text: "Heap memory is anonymous - it has no variable name, and is reached only through a pointer."
    correct: true
  - text: "Every `malloc` needs a matching `free`, or the program leaks."
    correct: true
  - text: "The heap is cleaned up automatically once nothing points at the memory any more."
feedback:
  general: "The heap exists precisely because the stack cannot do these things. A stack frame is destroyed on return, so anything a function needs to hand back has to live somewhere else; heap memory survives, which is why `malloc` inside a helper and `free` back in `main` is a normal pattern. Its size can be computed at runtime rather than fixed at compile time, and it has no name - the only handle you get is the pointer `malloc` returned, which is why losing that pointer is fatal. The false statement is the important one: C has **no garbage collector**. Losing the last pointer to a block does not release it; it leaks the block, because now nothing can ever free it."
---

Select **every** true statement about the heap.
