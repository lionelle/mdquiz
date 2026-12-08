---
id: m02-theory-stack-and-pass-by-value-v2
title: The stack and pass by value - variation 2
kind: multiple_select
points: 1
tags: [module-02, theory]
choices:
  - text: "Passing a large struct by value costs nothing, because C passes only its address."
  - text: "A local variable's lifetime ends when its function returns, so a pointer to it is left aimed at reclaimed memory."
    correct: true
  - text: "The stack grows without limit, so recursion depth is never a practical concern."
  - text: "Each call to a recursive function gets its own frame, with its own copy of every local variable."
    correct: true
  - text: "`scanf(\"%d\", &n)` needs the `&` because `scanf` has to be able to write into the caller's variable."
    correct: true
feedback:
  general: "The stack is automatic: space is reserved on the way in and reclaimed on the way out. That is what makes a local variable's lifetime exactly the lifetime of its call, and why returning `&local` is a bug - the address is still a number, the memory is still there, but it no longer belongs to you and the next call will reuse it. Recursion follows from the same mechanism: each call pushes a *fresh* frame, which is precisely why every level can have its own `n` without them interfering. And `scanf` is the everyday example of why pass-by-value forces you to hand over addresses: without `&`, `scanf` would receive a copy of `n` and fill that copy in. The two false statements are worth separating. A struct passed by value **is** copied, field by field - C does not secretly pass a pointer, which is why large structs are usually passed as `const` pointers instead. And the stack is a **fixed** budget, typically a few megabytes: exceeding it is exactly what a stack overflow is, and deep recursion is the usual way to get there."
---

Select **every** true statement about C's stack.
