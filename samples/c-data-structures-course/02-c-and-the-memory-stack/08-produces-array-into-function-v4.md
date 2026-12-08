---
id: m02-produces-array-into-function-v4
title: Passing an array into a function - variation 4
kind: fill_in_blank
points: 1
tags: [module-02, code-output]
blanks:
  a:
    answers: ["10 11 12"]
    match: exact
feedback:
  general: "Two things are going on, and it is worth separating them. First, the array really is modified: an array argument is not copied element by element - what gets passed is a pointer to the first element - so `stagger` receives the address of `main`'s array and writes straight into it. That is a genuine exception to the rule that a function cannot touch the caller's variables, and it is why array parameters need no explicit `&`. Second, the amount added is different on each pass, because it is `i` rather than a constant: index 0 gets +0, index 1 gets +1, index 2 gets +2. Starting from 10 10 10 that gives **10 11 12**, not 10 10 10 and not 12 12 12. Reading the loop variable as data rather than just as a position is a habit worth building - it is exactly what the sorting code in Module 04 does. And `stagger` still has to be told the size separately, because a pointer carries no length."
---

```c
#include <stdio.h>

void stagger(int arr[], int n) {
    for (int i = 0; i < n; i++) {
        arr[i] += i;
    }
}

int main(void) {
    int nums[3] = {10, 10, 10};
    stagger(nums, 3);
    printf("%d %d %d\n", nums[0], nums[1], nums[2]);
    return 0;
}
```

What does this program print? {{a}}

> Enter the three numbers separated by single spaces, exactly as printed.
