---
id: m03-theory-heap-vs-stack-v4
title: The heap compared to the stack - variation 4
kind: multiple_select
points: 1
tags: [module-03, theory]
choices:
  - text: "Heap memory is anonymous - it has no variable name, and is reached only through a pointer."
    correct: true
  - text: "Assigning a new `malloc` result to a pointer that already held one leaks the old block."
    correct: true
  - text: "The operating system reclaims a leaked block the moment the function that allocated it returns."
  - text: "A short-running program that leaks still produces correct output and exits normally, which is what makes leaks easy to ship."
    correct: true
  - text: "Because C has no garbage collector, the compiler warns you about every missing `free`."
feedback:
  general: "Anonymity is the defining property: a heap block has no name, so the pointer is the *only* way to reach it, and everything else follows from that. Overwrite the pointer and the block becomes unreachable - which is why assigning a new `malloc` result to a pointer that already held one leaks the old block, and it is the single most common way to leak: `p = malloc(...)` twice with no `free` between them abandons the first block where nothing can ever reach it. The two false statements are about who is watching, and the answer is nobody. The OS does reclaim everything when the **process exits**, but not on function return - a long-running program that leaks in a loop will exhaust memory long before it terminates. And the compiler cannot warn you, because whether a `free` is missing depends on paths through the program that are not decidable by reading it; that is precisely why `valgrind` exists and why this course asks you to run it. The program itself gives you no signal at all: it computes the right answers and exits with status 0, so a leak survives every test you would normally write."
---

Select **every** true statement about the heap.
