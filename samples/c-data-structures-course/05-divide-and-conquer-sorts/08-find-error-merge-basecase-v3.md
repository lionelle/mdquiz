---
id: m05-find-error-merge-basecase-v3
title: Find the error - the recursion that never ends - variation 3
kind: multiple_select
points: 1
tags: [module-05, debugging]
choices:
  - text: "Line 3"
    correct: true
  - text: "Line 5"
  - text: "Line 7"
  - text: "Line 8"
  - text: "Line 10"
feedback:
  general: "Line 3 stops one case too late. The comment above it is right about the intent - stop when the piece holds one element or none - but `left > right` is only true for an **empty** range, so a range holding exactly one element (`left == right`) falls straight through and recurses. Trace it: `merge_sort(arr, 3, 3)` computes `mid = 3`, calls `(3, 3)` on line 7, and that is the same call again. The recursion never bottoms out, each call pushes another stack frame, and the program dies of stack overflow. The guard must be `if (left >= right) return;`. This is a one-character bug with a total failure as its consequence, and it is worth noticing that the *comment* is correct while the code is not - which is exactly the situation where reading the comment instead of the condition costs you an hour. Check a base case by substituting the smallest inputs by hand: a single element and an empty range. Lines 5, 7, 8 and 10 are all correct - the midpoint, the two halves split as `left..mid` and `mid+1..right`, and the merge over the full range."
---

This merge sort compiles, runs, and then crashes with a stack overflow.

Select **every** line that must be changed.

```c
 1  void merge_sort(int arr[], int left, int right) {
 2      /* stop once the piece holds one element or none */
 3      if (left > right) return;
 4
 5      int mid = left + (right - left) / 2;
 6
 7      merge_sort(arr, left, mid);
 8      merge_sort(arr, mid + 1, right);
 9
10      merge(arr, left, mid, right);
11  }
```
