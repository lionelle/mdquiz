---
id: m02-find-error-missing-address-v4
title: Find the error - a function that changes nothing - variation 4
kind: multiple_select
points: 1
tags: [module-02, debugging]
choices:
  - text: "Line 11"
  - text: "Line 13"
  - text: "Line 6"
    correct: true
  - text: "Line 7"
    correct: true
  - text: "Line 12"
    correct: true
feedback:
  general: "Nothing here is a typo - the program does exactly what it says, which is the problem. `reset` is handed a *copy* of `count`, sets the copy to 0, and then its frame is popped, so `main`'s `count` never changes. Fixing it means changing three lines together, which is why all three are marked: line 6 must take a pointer (`void reset(int *count)`), line 7 must work through it (`*count = 0;`), and line 12 must pass the address (`reset(&count);`). Change only one or two and it will not compile. Line 11 declares `main`'s own `count` and line 13 prints it; both are correct as written. This one is worth noticing because the function body could hardly be simpler - a single assignment of a constant - and it still cannot do its job. The bug is never in the arithmetic; it is in *which variable* the arithmetic reaches. An alternative fix is to return the new value and assign it, which for a function this small is arguably the better design."
---

This program should print `0`, but it prints `7`.

Select **every** line that must be changed to fix it, using the pointer approach.

```c
 1  #include <stdio.h>
 2
 3  /* reset(count) should set the caller's counter back to zero.
 4     Compiled and run, this program prints 7 instead of 0. */
 5
 6  void reset(int count) {
 7      count = 0;
 8  }
 9
10  int main(void) {
11      int count = 7;
12      reset(count);
13      printf("%d\n", count);
14      return 0;
15  }
```
