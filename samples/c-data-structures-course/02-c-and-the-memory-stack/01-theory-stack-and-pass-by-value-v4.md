---
id: m02-theory-stack-and-pass-by-value-v4
title: The stack and pass by value - variation 4
kind: multiple_select
points: 1
tags: [module-02, theory]
choices:
  - text: "Because the stack is automatic, a function may safely return the address of one of its own local variables."
  - text: "Local variables are set to zero when their frame is pushed."
  - text: "An array argument decays to a pointer, so a function **can** modify the caller's array elements."
    correct: true
  - text: "The compiler needs a variable's type in order to know how many bytes its slot in the frame requires."
    correct: true
  - text: "A stack overflow is what happens when the frames pushed by nested calls exceed the space reserved for the stack."
    correct: true
feedback:
  general: "The array statement is the genuine exception to \"a function cannot touch the caller's variables\". An array argument is **not** copied element by element - it decays to a pointer to its first element - so `arr[i] = 0` inside the function writes into the caller's memory. Everything else about pass-by-value still holds; it is just that the value being passed is an address. Space is reserved by type, which is the practical reason C insists you declare one, and a stack overflow is simply running out of the fixed budget the stack was given. The two false statements are both dangerous beliefs. Returning `&local` is **not** safe: the frame is popped on return, so the address refers to memory that has been handed back and will be reused by the next call - it may even appear to work for a while, which is what makes it so hard to find. And locals are **not** zeroed; an uninitialized local holds whatever bytes were left there by whatever ran before, so it is indeterminate rather than 0. Initialize it yourself."
---

Select **every** true statement about C's stack.
