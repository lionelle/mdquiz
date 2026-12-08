---
id: m03-produces-malloc-array-v4
title: Returning heap memory from a function - variation 4
kind: fill_in_blank
points: 1
tags: [module-03, code-output]
blanks:
  a:
    answers: ["100 200 300"]
    match: exact
  b:
    answers: ["24"]
    match: exact
feedback:
  general: "`build` allocates on the heap, so the block outlives `build`'s stack frame. When `build` returns, its local `a` is popped, but the *address* it returned is still valid and `main` now holds the only pointer to that block - so the three elements are 100, 200 and 300. The size is where this one differs from the usual case: the array is of `long`, not `int`, and a `long` is **8** bytes on a 64-bit system, so `malloc(3 * sizeof(long))` asks for 24 rather than 12. That is exactly why the idiom is `n * sizeof(T)` and never `n * 4`: change the element type and the correct byte count changes with it, automatically. Getting this wrong in the other direction is a real bug rather than a style point - allocating `3 * sizeof(int)` for three `long`s reserves 12 bytes for something that needs 24, and the writes to `a[1]` and `a[2]` run straight off the end of the block. Note also that `%ld` is the format specifier for a `long`; using `%d` here is undefined behavior."
---

```c
#include <stdio.h>
#include <stdlib.h>

long *build(int n) {
    long *a = malloc(n * sizeof(long));
    for (int i = 0; i < n; i++) {
        a[i] = (i + 1) * 100;
    }
    return a;
}

int main(void) {
    long *a = build(3);
    printf("%ld %ld %ld\n", a[0], a[1], a[2]);
    free(a);
    return 0;
}
```

The program prints {{a}}

Assuming a `long` is 8 bytes, how many bytes did `malloc` request? {{b}}

> For the first blank, give the three numbers separated by single spaces.
