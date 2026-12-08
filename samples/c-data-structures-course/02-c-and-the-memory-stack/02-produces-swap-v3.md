---
id: m02-produces-swap-v3
title: Swapping with and without pointers - variation 3
kind: fill_in_blank
points: 1
tags: [module-02, code-output]
blanks:
  a:
    answers: ["7"]
    match: exact
  b:
    answers: ["2"]
    match: exact
  c:
    answers: ["2"]
    match: exact
  d:
    answers: ["7"]
    match: exact
feedback:
  general: "`bad_swap` receives copies. It swaps `a` and `b` perfectly well inside its own stack frame, and then that frame is popped and the work is thrown away - so `p` and `q` in `main` are untouched, still 7 and 2. `good_swap` receives the *addresses* of `p` and `q`, so `*a` and `*b` reach back into `main`'s frame and modify the originals: 2 and 7. The temporary `t` is worth a second look, because it is the one part that is the same in both versions and is genuinely necessary in both: without it the first assignment overwrites the value the second one needs, and you end up with two copies of the same number. This is the whole reason pointers exist for function calls, and the reason `scanf` needs `&` on its target."
---

```c
#include <stdio.h>

void bad_swap(int a, int b)   { int t = a;  a = b;  b = t;  }
void good_swap(int *a, int *b){ int t = *a; *a = *b; *b = t; }

int main(void) {
    int p = 7, q = 2;
    bad_swap(p, q);
    printf("%d %d\n", p, q);
    good_swap(&p, &q);
    printf("%d %d\n", p, q);
    return 0;
}
```

The first line printed is {{a}} {{b}}

The second line printed is {{c}} {{d}}

> Enter one number per blank, no spaces.
