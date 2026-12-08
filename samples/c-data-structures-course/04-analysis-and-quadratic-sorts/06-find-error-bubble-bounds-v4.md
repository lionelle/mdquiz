---
id: m04-find-error-bubble-bounds-v4
title: Find the error - reading past the end - variation 4
kind: multiple_select
points: 1
tags: [module-04, debugging]
choices:
  - text: "Line 5"
  - text: "Line 7"
  - text: "Line 6"
    correct: true
  - text: "Line 9"
  - text: "Line 10"
feedback:
  general: "Line 6 uses `<=` where it needs `<`. On the first outer pass `i` is 0, so `j` runs up to `n - 1`, and the body then reads `arr[j + 1]` - that is `arr[n]`, one element past the end of an array whose last valid index is `n - 1`. Built with `-fsanitize=address` this reports a heap-buffer-overflow; built normally it often appears to work, which is what makes it dangerous. And it is not only a read: if the value past the end is smaller than `arr[n-1]`, the `if` fires and the swap **writes** there too, throwing the array's largest element outside the array and dragging a foreign value in. The fix is `j < n - 1 - i`. The single most useful habit here is to look at the largest index the body actually touches, not the one in the condition: this loop's condition mentions `j`, but the body reaches `j + 1`, so the bound has to be one lower than it would otherwise be. Line 5's comment is accurate and line 4's outer loop is correct - after pass `i` the last `i` values are final, and `n - 1` passes are enough. Lines 7-11 are an ordinary compare-and-swap."
---

This bubble sort reads **and can write** past the end of the array. Compiled with `-fsanitize=address` it reports a heap-buffer-overflow; compiled normally it may appear to work, or may return a corrupted array.

The loop bound itself is written incorrectly on one line. **Which line is it?**

```c
 1  void bubble_sort(int arr[], int n) {
 2      int temp;
 3
 4      for (int i = 0; i < n - 1; i++) {
 5          /* the last i values are already in place */
 6          for (int j = 0; j <= n - 1 - i; j++) {
 7              if (arr[j] > arr[j + 1]) {
 8                  temp = arr[j];
 9                  arr[j] = arr[j + 1];
10                  arr[j + 1] = temp;
11              }
12          }
13      }
14  }
```
