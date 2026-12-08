---
id: m03-spot-the-leak-v4
title: Which diagram shows a memory leak? - variation 4
kind: multiple_choice
points: 1
tags: [module-03, diagram]
choices:
  - file: parts/m03-09-lk-v4-a.md
  - file: parts/m03-09-lk-v4-b.md
  - file: parts/m03-09-lk-v4-c.md
    correct: true
feedback:
  general: "A leak is not 'memory is allocated' - it is **allocated memory that nothing can reach**. Count the blocks and count the arrows arriving at them. The leaking diagram has two blocks and both pointers aimed at the **same** one: `a` was pointed at 0x2200, then `a = b;` overwrote it, so 0x2200 now has no arrow at all. Sixteen bytes are reserved that nothing can ever free. That is the pattern to recognize - assigning one pointer to another does not copy the *block*, it copies the address, and whatever the target used to point at is abandoned. The other two are both fine. Two pointers at one block is aliasing: nothing is lost, though it does mean the block must be freed exactly once, and `free(a); free(b);` would be a double free. Two pointers at two blocks is the ordinary healthy case - two allocations, two owners, two `free` calls needed. Notice that the leaking diagram and the aliasing diagram look almost identical at a glance: both have two stack pointers holding the same address. The difference is entirely in the **second heap block sitting there unreferenced**, which is why counting arrows into every block beats reading the stack side."
---

Each diagram shows the stack and heap at some point in a program. Which one shows a **memory leak**?
