---
id: m03-find-error-memory-leak-v2
title: Find the error - the pointer that gets lost - variation 2
kind: multiple_select
points: 1
tags: [module-03, debugging]
choices:
  - text: "Because line 10 frees `buf`, both allocations are released."
  - text: "The block allocated on line 5 is leaked, because line 7 overwrites the only pointer to it."
    correct: true
  - text: "The program crashes at line 8."
  - text: "`free(buf)` on line 10 releases only the second block."
    correct: true
  - text: "Adding `free(buf);` just before line 7 fixes the leak."
    correct: true
feedback:
  general: "This is the most common way to leak, and it does not look like a mistake at all. Line 5 reserves a block and puts its address in `buf`. Line 7 reserves a **second** block and stores that address in the same variable - and the moment it does, the first address is gone. The 40 bytes from line 5 are still reserved, still counted against the program, and there is now no pointer anywhere that refers to them, so they can never be freed. `free(buf)` on line 10 does exactly what it says: it releases the block `buf` currently points at, which is the second one. It has no way of knowing about a block whose address was discarded three lines earlier. The fix is to free the old block *while you can still reach it* - `free(buf);` immediately before the second `malloc`. Note the program does **not** crash: `buf[0] = 2` writes into perfectly valid memory from the second allocation, the output is correct, and the exit status is 0. That is what makes leaks so easy to ship."
---

```c
 1  #include <stdio.h>
 2  #include <stdlib.h>
 3
 4  int main(void) {
 5      int *buf = malloc(10 * sizeof(int));
 6      buf[0] = 1;
 7      buf = malloc(20 * sizeof(int));
 8      buf[0] = 2;
 9      printf("%d\n", buf[0]);
10      free(buf);
11      return 0;
12  }
```

Select **every** true statement about this program.
