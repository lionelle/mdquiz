---
id: m05-find-error-merge-basecase-v2
title: Find the error - the recursion that never ends - variation 2
kind: multiple_select
points: 1
tags: [module-05, debugging]
choices:
  - text: "Line 2"
  - text: "Line 4"
  - text: "Line 6"
  - text: "Line 9"
  - text: "Line 7"
    correct: true
feedback:
  general: "Line 7 hands the right-hand recursive call a range starting at `mid` instead of `mid + 1`, so the two halves **overlap** at the midpoint - and, fatally, the right half is not actually smaller than the range it came from. Consider `merge_sort(arr, 0, 1)`: `mid` is 0, so line 6 calls `(0, 0)` which returns, and line 7 calls `(0, 1)` - exactly the call we are already inside. The recursion never bottoms out, each call pushes another stack frame, and the program dies of stack overflow. That is the concrete link back to Module 02: an unbounded recursion is not an infinite loop, it is a memory exhaustion, and the crash is a segmentation fault rather than a hang. The fix is `merge_sort(arr, mid + 1, right);` - the element at `mid` belongs to the left half, so the right half must begin one past it. The general rule worth carrying: every recursive call must be on a **strictly smaller** problem, and it is worth checking that explicitly at the smallest cases rather than trusting that it looks right. Line 2's base case is correct, line 4's midpoint calculation is correct, and line 9's merge is given the right three arguments."
---

This merge sort compiles, runs, and then crashes with a stack overflow.

Select **every** line that must be changed.

```c
 1  void merge_sort(int arr[], int left, int right) {
 2      if (left >= right) return;
 3
 4      int mid = left + (right - left) / 2;
 5
 6      merge_sort(arr, left, mid);
 7      merge_sort(arr, mid, right);
 8
 9      merge(arr, left, mid, right);
10  }
```
