---
id: m02-theory-stack-and-pass-by-value-v3
title: The stack and pass by value - variation 3
kind: multiple_select
points: 1
tags: [module-02, theory]
choices:
  - text: "Assigning to a parameter inside a function changes the caller's argument."
  - text: "Space for a local is reserved on the way in and reclaimed on the way out, with no `free` required."
    correct: true
  - text: "A parameter behaves exactly like a local variable that was initialized from the argument."
    correct: true
  - text: "`sizeof` applied to a pointer parameter tells you how many elements the caller's array holds."
  - text: "Two different calls to the same function can have their locals at different addresses."
    correct: true
feedback:
  general: "The cleanest way to think about a parameter is that it **is** a local variable - one the compiler initialized for you from the argument. Everything else follows. Assigning to it just changes that local, which is why `bad_swap` swaps nothing and why reaching the caller's variable requires a pointer. Its space comes and goes with the frame, so there is no `free` to write and no leak to worry about. And because frames are pushed wherever the stack top happens to be, the same local can sit at a different address on each call - stack addresses are not stable, which matters the moment you start saving them. The `sizeof` statement is the important false one. Once an array is passed to a function the parameter is a **pointer**, so `sizeof` on it gives the size of a pointer - 8 bytes on this platform - regardless of whether the caller passed 3 elements or 3000. The length is simply not carried along, which is why every array function in this course takes an explicit `int n` alongside it."
---

Select **every** true statement about C's stack.
