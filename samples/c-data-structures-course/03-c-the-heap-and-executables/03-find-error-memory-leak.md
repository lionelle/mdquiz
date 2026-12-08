---
id: m03-find-error-memory-leak
title: Find the error - the pointer that gets lost
kind: multiple_select
points: 1
tags: [module-03, debugging]
choices:
  - text: "Line 5 allocates memory that this program never frees."
    correct: true
  - text: "After line 12, nothing in the program can reach the block allocated on line 5."
    correct: true
  - text: "Adding `free(data);` just before line 12 fixes the leak."
    correct: true
  - text: "The leak fixes itself when `report` returns, because `data` goes out of scope."
  - text: "The program will crash when it runs."
feedback:
  general: "`report` mallocs a block, uses it, and returns without freeing it. The local pointer `data` is popped off the stack with the rest of the frame - and that is exactly the problem, not the solution. The block on the heap is untouched by that; what is destroyed is the only address that could reach it. From line 12 onward the memory is allocated, unreachable, and unfreeable: a textbook leak. `free(data)` before the return is the fix, and it has to happen while the pointer still exists. Note the program does **not** crash - it produces correct output and exits normally, which is what makes leaks so easy to ship. Tools like `valgrind` exist because the program itself will not tell you."
---

```c
 1  #include <stdio.h>
 2  #include <stdlib.h>
 3
 4  void report(int n) {
 5      int *data = malloc(n * sizeof(int));
 6      for (int i = 0; i < n; i++) {
 7          data[i] = i;
 8      }
 9      for (int i = 0; i < n; i++) {
10          printf("%d ", data[i]);
11      }
12  }
13
14  int main(void) {
15      report(5);
16      return 0;
17  }
```

Select **every** true statement about this program.
