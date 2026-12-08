---
id: m03-find-error-memory-leak-v3
title: Find the error - the pointer that gets lost - variation 3
kind: multiple_select
points: 1
tags: [module-03, debugging]
choices:
  - text: "The `free` on line 14 covers every path out of the function."
  - text: "When `n` is greater than 100, the function returns at line 10 and leaks the block allocated on line 5."
    correct: true
  - text: "Line 7 does not leak, because the allocation failed and there is nothing to free."
    correct: true
  - text: "Moving the `n > 100` check above line 5 would not fix the leak."
  - text: "When `n` is 5, no memory is leaked."
    correct: true
feedback:
  general: "There are three ways out of this function and only one of them frees anything. The path through line 15 is fine - it reaches `free(data)` on line 14 first, so calling `process(5)` leaks nothing. The path through line 10 is the bug: by then the allocation has succeeded, `data` holds a real address, and the function returns without freeing it, so `process(200)` reserves 800 bytes and abandons them. That is why the claim about line 14 covering every path is false; it covers exactly one. Line 7 is the interesting case and it is **not** a leak: `malloc` returned `NULL`, meaning no memory was reserved at all, so there is nothing to release. (`free(NULL)` would also be harmless, but it is not needed.) Moving the `n > 100` check above line 5 **would** fix the leak - reject the bad input before you reserve anything, and the early return has nothing to leak. That is the general lesson: every `return` between a `malloc` and its `free` is a leak waiting to be added, so either validate first or make sure each exit cleans up."
---

```c
 1  #include <stdio.h>
 2  #include <stdlib.h>
 3
 4  int process(int n) {
 5      int *data = malloc(n * sizeof(int));
 6      if (data == NULL) {
 7          return -1;
 8      }
 9      if (n > 100) {
10          return -2;
11      }
12      data[0] = n;
13      int result = data[0];
14      free(data);
15      return result;
16  }
```

Select **every** true statement about this function.
