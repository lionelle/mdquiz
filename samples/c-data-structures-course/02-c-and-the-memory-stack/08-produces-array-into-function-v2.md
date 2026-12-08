---
id: m02-produces-array-into-function-v2
title: Passing an array into a function - variation 2
kind: fill_in_blank
points: 1
tags: [module-02, code-output]
blanks:
  a:
    answers: ["4 8 12"]
    match: exact
feedback:
  general: "This looks like it should fail for the same reason `bad_swap` fails - C passes by value, so surely `scale` gets a copy? It does, but of *what*. An array argument is not copied element by element; what gets passed is a pointer to the first element. `scale` therefore receives the address of the real array and `arr[i] *= 2` writes straight into `main`'s memory, so the values really do change: 4 8 12. This is a genuine exception to the mental model that a function cannot touch the caller's variables, and it is why array parameters do not need an explicit `&`. It is also why `scale` has to be told the size separately - a pointer carries no length, so `sizeof(arr)` inside the function would report 8, the size of a pointer, not 12."
---

```c
#include <stdio.h>

void scale(int arr[], int n) {
    for (int i = 0; i < n; i++) {
        arr[i] *= 2;
    }
}

int main(void) {
    int nums[3] = {2, 4, 6};
    scale(nums, 3);
    printf("%d %d %d\n", nums[0], nums[1], nums[2]);
    return 0;
}
```

What does this program print? {{a}}

> Enter the three numbers separated by single spaces, exactly as printed.
