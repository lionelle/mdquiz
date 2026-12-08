---
id: m03-produces-malloc-array-v3
title: Returning heap memory from a function - variation 3
kind: fill_in_blank
points: 1
tags: [module-03, code-output]
blanks:
  a:
    answers: ["0 1 4 9 16"]
    match: exact
  b:
    answers: ["20"]
    match: exact
feedback:
  general: "`build` allocates on the heap, so the block outlives `build`'s stack frame. When `build` returns, its local `a` is popped, but the *address* it returned is still valid and `main` now holds the only pointer to that block. The body stores `i * i`, so the five elements are the squares 0, 1, 4, 9 and 16 - note that the last value stored is 16 at index 4, not 25, because the loop stops when `i` reaches n. Had `build` declared `int a[5];` as a local array instead, that memory would have been popped with the frame and the returned pointer would be dangling. As for the size: `malloc(n * sizeof(int))` with n = 5 and a 4-byte `int` asks for 20 bytes. Always write `sizeof(int)` rather than the literal 4, so the code stays correct on a machine where it is not 4."
---

```c
#include <stdio.h>
#include <stdlib.h>

int *build(int n) {
    int *a = malloc(n * sizeof(int));
    for (int i = 0; i < n; i++) {
        a[i] = i * i;
    }
    return a;
}

int main(void) {
    int *a = build(5);
    printf("%d %d %d %d %d\n", a[0], a[1], a[2], a[3], a[4]);
    free(a);
    return 0;
}
```

The program prints {{a}}

Assuming an `int` is 4 bytes, how many bytes did `malloc` request? {{b}}

> For the first blank, give the five numbers separated by single spaces.
