---
id: m06-theory-stacks-queues-v2
title: Stacks and queues - variation 2
kind: multiple_select
points: 1
tags: [module-06, theory]
choices:
  - text: "A queue built on a **circular** buffer keeps front and back indices and wraps them, so neither end costs a shift."
    correct: true
  - text: "The call stack that holds function frames is a stack in exactly this sense."
    correct: true
  - text: "Popping an empty stack is an error condition the implementation has to handle."
    correct: true
  - text: "A stack and a queue differ in what they can store."
  - text: "Reversing a sequence is naturally done with a queue."
feedback:
  general: "A stack and a queue are defined entirely by **where you are allowed to touch them**, not by what they hold or what stores them - which is why they do not differ in what they can store, since both can hold anything at all. The circular buffer is the module's answer to a queue's awkward shape: a plain vector makes removal from the front $O(n)$ because everything shifts down, so instead you keep a front index and a back index and let them wrap around the array, which makes both ends $O(1)$ and reuses the vacated slots. The call stack really is the same structure - each call pushes a frame and each return pops the most recent one, which is why recursion works and why a stack overflow is exactly what its name says. Underflow is a real case to handle: popping an empty stack has no sensible value to return, so an implementation must either signal an error or make the caller check `is_empty` first, and quietly returning garbage is how these bugs get shipped. Reversal is the giveaway property of a **stack**, not a queue: push everything and pop it all back out and the order is inverted, whereas a queue would hand it back in the order it went in."
---

Select **every** true statement.
