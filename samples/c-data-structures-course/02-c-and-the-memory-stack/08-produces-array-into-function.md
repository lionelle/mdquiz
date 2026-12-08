---
id: m02-produces-array-into-function
title: Passing an array into a function
kind: fill_in_blank
points: 1
tags: [module-02, code-output]
blanks:
  a:
    answers: ["2 3 4"]
    match: exact
feedback:
  general: "This looks like it should fail for the same reason `bad_swap` fails - C passes by value, so surely `bump` gets a copy? It does, but of *what*. An array argument is not copied element by element; what gets passed is a pointer to the first element. `bump` therefore receives the address of the real array and `arr[i] += 1` writes straight into `main`'s memory, so the values really do change: 2 3 4. This is a genuine exception to the mental model that a function cannot touch the caller's variables, and it is why array parameters do not need an explicit `&`. It is also why `bump` has to be told the size separately - a pointer carries no length."
---

```c
#include <stdio.h>

void bump(int arr[], int n) {
    for (int i = 0; i < n; i++) {
        arr[i] += 1;
    }
}

int main(void) {
    int nums[3] = {1, 2, 3};
    bump(nums, 3);
    printf("%d %d %d\n", nums[0], nums[1], nums[2]);
    return 0;
}
```

What does this program print? {{a}}

> Enter the three numbers separated by single spaces, exactly as printed.
