---
id: m03-theory-heap-vs-stack-v2
title: The heap compared to the stack - variation 2
kind: multiple_select
points: 1
tags: [module-03, theory]
choices:
  - text: "A heap block is released automatically once the pointer that referred to it goes out of scope."
  - text: "`malloc` can fail, and returns `NULL` when it does."
    correct: true
  - text: "A heap block's size is fixed at compile time, exactly as a local array's is."
  - text: "The pointer *variable* usually lives on the stack even though the block it refers to lives on the heap."
    correct: true
  - text: "Freeing the same block twice is a bug, not a harmless no-op."
    correct: true
feedback:
  general: "The split between the pointer and the block is the idea to hold on to. `int *p = malloc(...)` creates **two** things in two different places: a pointer variable in the current stack frame, and an anonymous block on the heap. They have different lifetimes, and almost every heap bug comes from confusing the two. That is why a block is **not** released automatically when the pointer that referred to it goes out of scope - when the pointer goes out of scope the *pointer* is destroyed and the block is not, which is a leak rather than a cleanup. `malloc` really can fail, most obviously on an absurd request, and it reports that by returning `NULL`; checking for it is why `if (p == NULL)` appears right after every allocation in this course. Sizes are decided at **run time**, which is the whole reason the heap exists - `malloc(n * sizeof(int))` works with an `n` read from the user, and a local `int a[n]` in the C this course teaches does not. And a double `free` is undefined behavior: it corrupts the allocator's own bookkeeping, so the crash usually happens later, somewhere unrelated. Setting a pointer to `NULL` after freeing it is the cheap defense, since `free(NULL)` genuinely is harmless."
---

Select **every** true statement about the heap.
