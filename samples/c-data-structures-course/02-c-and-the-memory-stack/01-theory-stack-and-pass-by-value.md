---
id: m02-theory-stack-and-pass-by-value
title: The stack and pass by value
kind: multiple_select
points: 1
tags: [module-02, theory]
choices:
  - text: "A function's local variables and parameters are pushed onto the stack when it is called, and popped off when it returns."
    correct: true
  - text: "C passes arguments **by value**, so a function receives a copy and cannot change the caller's variable unless it is given a pointer."
    correct: true
  - text: "The amount of stack space a variable takes is decided by its declared type."
    correct: true
  - text: "Deep recursion can exhaust the stack, which is where a stack overflow comes from."
    correct: true
  - text: "Stack memory must be released by the programmer once the function returns."
feedback:
  general: "The stack is automatic: space is reserved on the way in and reclaimed on the way out, which is exactly why you do not free it and exactly why a local variable is gone once its function returns. That reclaiming is also what makes deep recursion dangerous - each call adds another frame, and the stack has a fixed budget. Because the call copies its arguments, changing a parameter inside a function changes only that copy; passing `&x` and working through the pointer is how you reach the original. And since space is reserved by type, the compiler needs to know the type to know how many bytes to set aside - one of the reasons C insists you declare it."
---

Select **every** true statement about C's stack.
