---
id: m02-produces-array-into-function-v3
title: Passing an array into a function - variation 3
kind: fill_in_blank
points: 1
tags: [module-02, code-output]
blanks:
  a:
    answers: ["4 5 6"]
    match: exact
feedback:
  general: "This looks like it should fail for the same reason `bad_swap` fails - C passes by value, so surely `decay` gets a copy? It does, but of *what*. An array argument is not copied element by element; what gets passed is a pointer to the first element. `decay` therefore receives the address of the real array and `arr[i] -= 1` writes straight into `main`'s memory, so the values really do change: 4 5 6. Compare this directly with a plain `int` parameter, which is the whole point of the pairing: `void bump(int x) { x -= 1; }` changes nothing at all, while the loop above changes everything it touches. The difference is not that one is a loop and the other is not - it is that an array decays to a pointer and a lone `int` does not. It is also why `decay` has to be told the size separately: a pointer carries no length."
---

```c
#include <stdio.h>

void decay(int arr[], int n) {
    for (int i = 0; i < n; i++) {
        arr[i] -= 1;
    }
}

int main(void) {
    int nums[3] = {5, 6, 7};
    decay(nums, 3);
    printf("%d %d %d\n", nums[0], nums[1], nums[2]);
    return 0;
}
```

What does this program print? {{a}}

> Enter the three numbers separated by single spaces, exactly as printed.
