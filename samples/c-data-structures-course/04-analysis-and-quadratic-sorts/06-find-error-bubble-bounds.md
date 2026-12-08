---
id: m04-find-error-bubble-bounds
title: Find the error - reading past the end
kind: multiple_select
points: 1
tags: [module-04, debugging]
choices:
  - text: "Line 5"
    correct: true
  - text: "Line 4"
  - text: "Line 6"
  - text: "Line 7"
  - text: "Line 9"
feedback:
  general: "Line 5 runs `j` up to `n - 1`, and the body then reads `arr[j + 1]`, which on the final iteration is `arr[n]` - one element past the end of the array. That is out of bounds, and it is not only a read: if the value sitting past the end happens to be smaller than `arr[n-1]`, the `if` fires and the swap **writes** there too, throwing the array's largest element out of the array and pulling a neighboring value in. The result is a corrupted, unsorted array rather than a silent near-miss. It is still not a compiler error and often not a crash, which is what makes it dangerous. The condition must be `j < n - 1 - i`, or at minimum `j < n - 1`. Line 4's outer loop is correct: after pass `i` the last `i` values are already final, and running the outer loop `n - 1` times is enough. Lines 6, 7 and 9 are an ordinary compare-and-swap and are correct. This is exactly the class of bug the sanitizer builds and `valgrind` exist to catch, because the program will often appear to work."
---

This bubble sort reads **and writes** past the end of the array. Run on `5 3 1 4 2` it returns `1 -999 2 3 4` - unsorted, with the largest element thrown outside the array and whatever sat next to it dragged in.

The loop bound itself is written incorrectly on one line. **Which line is it?**

(Adding an extra condition to the `if` would also stop the overrun, but that patches the symptom - the question is where the wrong bound is written.)

```c
 1  void bubble_sort(int arr[], int n) {
 2      int temp;
 3
 4      for (int i = 0; i < n - 1; i++) {
 5          for (int j = 0; j < n - i; j++) {
 6              if (arr[j] > arr[j + 1]) {
 7                  temp = arr[j];
 8                  arr[j] = arr[j + 1];
 9                  arr[j + 1] = temp;
10              }
11          }
12      }
13  }
```
