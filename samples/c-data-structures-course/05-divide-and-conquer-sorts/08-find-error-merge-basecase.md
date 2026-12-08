---
id: m05-find-error-merge-basecase
title: Find the error - the recursion that never ends
kind: multiple_select
points: 1
tags: [module-05, debugging]
choices:
  - text: "Line 2"
    correct: true
  - text: "Line 5"
  - text: "Line 6"
  - text: "Line 7"
  - text: "Line 9"
feedback:
  general: "Line 2 is the base case, and it is written backwards. Recursion stops when the piece is **small enough**, which for merge sort means one element or none - so the guard must be `if (left >= right) return;`. As written, `left <= right` returns immediately for every ordinary range and only recurses on empty ones, so the function does nothing at all for a real array. Getting it inverted the other way - omitting the base case entirely - is the more famous version of this bug: the recursion never bottoms out, each call pushes another frame onto the stack, and the program dies of stack overflow, which is the concrete link back to Module 02. Lines 5 to 9 are correct: the midpoint calculation, the two recursive halves, and the merge are all as they should be."
---

This merge sort compiles, runs, and leaves the array completely unsorted.

Select **every** line that must be changed.

```c
 1  void merge_sort(int arr[], int left, int right) {
 2      if (left <= right) return;
 3
 4      int mid = left + (right - left) / 2;
 5
 6      merge_sort(arr, left, mid);
 7      merge_sort(arr, mid + 1, right);
 8
 9      merge(arr, left, mid, right);
10  }
```
