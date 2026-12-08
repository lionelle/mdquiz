---
id: m03-theory-heap-vs-stack-v3
title: The heap compared to the stack - variation 3
kind: multiple_select
points: 1
tags: [module-03, theory]
choices:
  - text: "Reading through a pointer after `free` is safe as long as nothing else has allocated since."
  - text: "A function may `malloc` a block and return its address, and the caller can still use it."
    correct: true
  - text: "The heap is generally far larger than the stack, which is why big arrays belong there."
    correct: true
  - text: "`free` needs only the pointer - it is not told how many bytes to release."
    correct: true
  - text: "Heap memory is faster to allocate than stack memory, because there is no frame to push."
feedback:
  general: "Returning heap memory from a function is the pattern the heap exists for: the block outlives the frame, so the address stays valid after the return, and `main` can go on using it. Compare that with returning the address of a local array, which hands back memory that has just been reclaimed. Size is the other big reason to reach for the heap - the stack is a fixed budget of a few megabytes, while the heap can grow into the gigabytes, so a million-element array goes on the heap or not at all. And `free(p)` really does take only the pointer: the allocator recorded the block's size in its own bookkeeping when it handed the memory out, which is also why you must pass back exactly the pointer `malloc` gave you, not one you have advanced with `p++`. The two false statements are worth separating. Reading after `free` is undefined behavior **regardless** of whether anything reallocated - the block is no longer yours, the allocator may have written its own data into it, and the fact that it often still shows the old values is what makes the bug so hard to find. And heap allocation is decidedly **slower**: pushing a frame adjusts one register, whereas `malloc` has to search its structures for a suitable block."
---

Select **every** true statement about the heap.
