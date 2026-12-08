---
id: m05-find-error-merge-basecase-v4
title: Find the error - the merge in the wrong place - variation 4
kind: multiple_select
points: 1
tags: [module-05, debugging]
choices:
  - text: "Line 2"
  - text: "Line 4"
  - text: "Line 6"
    correct: true
  - text: "Line 8"
  - text: "Line 9"
feedback:
  general: "This one terminates perfectly happily and simply returns the wrong answer, which makes it harder to find than a crash. Line 6 merges **before** the recursive calls have run, so it is merging two halves that are not yet sorted - and merging assumes sorted inputs, since it works by repeatedly taking whichever front element is smaller. Given unsorted halves it produces an interleaving that is neither sorted nor useful, and the recursive calls then sort pieces of that scrambled arrangement. Run on `5 3 8 1 9 2 7 4` it returns `3 5 1 8 4 7 2 9`. The fix is to move line 6 below the two recursive calls: merge sort's work happens on the way back **up** the recursion, once both halves are genuinely sorted, and that ordering is not a stylistic choice but the correctness condition for the merge. Contrast quick sort, which does its partitioning on the way **down** and needs nothing after the calls return - being able to say which family an algorithm belongs to tells you where its work must sit. Line 2's base case is correct, line 4's midpoint is correct, and lines 8 and 9 split the range properly."
---

This merge sort compiles, runs, and leaves the array unsorted. On `5 3 8 1 9 2 7 4` it returns `3 5 1 8 4 7 2 9`.

A single statement is in the wrong place. Select the line it currently sits on.

```c
 1  void merge_sort(int arr[], int left, int right) {
 2      if (left >= right) return;
 3
 4      int mid = left + (right - left) / 2;
 5
 6      merge(arr, left, mid, right);
 7
 8      merge_sort(arr, left, mid);
 9      merge_sort(arr, mid + 1, right);
10  }
```
