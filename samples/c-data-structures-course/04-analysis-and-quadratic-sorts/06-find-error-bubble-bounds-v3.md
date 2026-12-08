---
id: m04-find-error-bubble-bounds-v3
title: Find the error - reading past the end - variation 3
kind: multiple_select
points: 1
tags: [module-04, debugging]
choices:
  - text: "Line 2"
  - text: "Line 3"
  - text: "Line 8"
  - text: "Line 11"
  - text: "Line 7"
    correct: true
feedback:
  general: "This one runs off the **front** rather than the end, which is the same class of mistake seen from the other side. Line 7 lets `j` reach -1 and then evaluates `arr[j]`, so it reads `arr[-1]` - the memory immediately before the array, which the program does not own. Built with `-fsanitize=address` this reports a heap-buffer-overflow; built normally it usually reads some unrelated value and carries on, and whether the loop then stops depends entirely on what that garbage happens to be. The condition must be `j >= 0`. Note that C evaluates `&&` left to right and stops as soon as the left side is false, so with the correct bound `arr[j]` is never reached when `j` is -1 - the short circuit is doing real work here, not just saving time. That is worth knowing: swapping the two halves of the condition to `arr[j] > key && j >= 0` would reintroduce exactly this bug even with `>= 0` written correctly. The rest is a standard insertion sort: line 3 saves the value being placed, line 8 shifts an element right, and line 11 drops `key` into the gap. Line 2 correctly starts at 1, since a one-element prefix is already sorted."
---

This insertion sort reads **and writes** outside the array - once `j` reaches -2, the final `arr[j + 1] = key` stores into `arr[-1]`. Compiled with `-fsanitize=address` it reports a heap-buffer-overflow; compiled normally it may appear to work, or may return a corrupted array.

The loop bound itself is written incorrectly on one line. **Which line is it?**

```c
 1  void insertion_sort(int arr[], int n) {
 2      for (int i = 1; i < n; i++) {
 3          int key = arr[i];
 4          int j = i - 1;
 5
 6          /* shift everything greater than key one slot right */
 7          while (j >= -1 && arr[j] > key) {
 8              arr[j + 1] = arr[j];
 9              j--;
10          }
11          arr[j + 1] = key;
12      }
13  }
```
