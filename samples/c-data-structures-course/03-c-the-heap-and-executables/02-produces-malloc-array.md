---
id: m03-produces-malloc-array
title: Returning heap memory from a function
kind: fill_in_blank
points: 1
tags: [module-03, code-output]
blanks:
  a:
    answers: ["0 10 20"]
    match: exact
  b:
    answers: ["12"]
    match: exact
feedback:
  general: "`build` allocates on the heap, so the block outlives `build`'s stack frame. When `build` returns, its local `a` is popped, but the *address* it returned is still valid and `main` now holds the only pointer to that block - so `a[0]`, `a[1]`, `a[2]` are 0, 10, 20. Had `build` declared `int a[3];` as a local array instead, that memory would have been popped with the frame and the returned pointer would be dangling. As for the size: `malloc(n * sizeof(int))` with n = 3 and a 4-byte `int` asks for 12 bytes. Always write `sizeof(int)` rather than the literal 4, so the code stays correct on a machine where it is not 4."
---

```c
#include <stdio.h>
#include <stdlib.h>

int *build(int n) {
    int *a = malloc(n * sizeof(int));
    for (int i = 0; i < n; i++) {
        a[i] = i * 10;
    }
    return a;
}

int main(void) {
    int *a = build(3);
    printf("%d %d %d\n", a[0], a[1], a[2]);
    free(a);
    return 0;
}
```

The program prints {{a}}

Assuming an `int` is 4 bytes, how many bytes did `malloc` request? {{b}}

> For the first blank, give the three numbers separated by single spaces.
