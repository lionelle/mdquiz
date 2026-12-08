---
id: m02-produces-swap-v4
title: Swapping with and without pointers - variation 4
kind: fill_in_blank
points: 1
tags: [module-02, code-output]
blanks:
  a:
    answers: ["1"]
    match: exact
  b:
    answers: ["6"]
    match: exact
  c:
    answers: ["1"]
    match: exact
  d:
    answers: ["6"]
    match: exact
feedback:
  general: "Read the order of the calls carefully - this version runs `good_swap` **first**. It receives the *addresses* of `p` and `q`, so `*a` and `*b` reach back into `main`'s frame and swap the originals: 6 and 1 become 1 and 6, and that is the first line printed. Then `bad_swap` runs on the already-swapped values. It receives copies, swaps them perfectly well inside its own frame, and that frame is popped and the work thrown away - so the second line is **identical** to the first, 1 and 6. Two lines the same is the correct answer here, and it is the clearest possible demonstration of the point: a function that swaps by value produces no observable effect at all. If you expected the second line to swap back to 6 and 1, that is precisely the mental model this question is checking."
---

```c
#include <stdio.h>

void bad_swap(int a, int b)   { int t = a;  a = b;  b = t;  }
void good_swap(int *a, int *b){ int t = *a; *a = *b; *b = t; }

int main(void) {
    int p = 6, q = 1;
    good_swap(&p, &q);
    printf("%d %d\n", p, q);
    bad_swap(p, q);
    printf("%d %d\n", p, q);
    return 0;
}
```

The first line printed is {{a}} {{b}}

The second line printed is {{c}} {{d}}

> Enter one number per blank, no spaces.
