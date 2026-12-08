---
id: m04-find-error-bubble-bounds-v2
title: Find the error - reading past the end - variation 2
kind: multiple_select
points: 1
tags: [module-04, debugging]
choices:
  - text: "Line 2"
  - text: "Line 4"
    correct: true
  - text: "Line 5"
  - text: "Line 9"
  - text: "Line 10"
feedback:
  general: "Line 4 runs `j` all the way to `n` inclusive, so the body reads `arr[n]` - one element past the end of an array whose last valid index is `n - 1`. Built with `-fsanitize=address` this reports a heap-buffer-overflow immediately; built normally it often appears to work, which is what makes it dangerous. And it is not only a read: if whatever sits past the end happens to be smaller than everything in the array, `min` is set to `n`, and the swap on lines 9-11 then **writes** there too - throwing a real element out of the array and pulling a foreign value in. The bound must be `j < n`. Line 2's outer loop is correct: once the first `n - 1` positions hold the right values the last one has nowhere else to be, so stopping at `n - 1` is right rather than an off-by-one. Line 5 is an ordinary comparison and lines 9-11 are a correct three-line swap. The general rule is worth stating plainly: with a zero-based array of `n` elements, a loop that indexes `arr[j]` directly must use `j < n`, and `<=` is almost always wrong."
---

This selection sort reads **and can write** past the end of the array. Compiled with `-fsanitize=address` it reports a heap-buffer-overflow; compiled normally it may appear to work, or may return a corrupted array.

The loop bound itself is written incorrectly on one line. **Which line is it?**

```c
 1  void selection_sort(int arr[], int n) {
 2      for (int i = 0; i < n - 1; i++) {
 3          int min = i;
 4          for (int j = i + 1; j <= n; j++) {
 5              if (arr[j] < arr[min]) {
 6                  min = j;
 7              }
 8          }
 9          int temp = arr[i];
10          arr[i] = arr[min];
11          arr[min] = temp;
12      }
13  }
```
