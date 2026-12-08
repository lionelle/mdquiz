---
id: m04-produces-selection-table
title: Complete the selection sort trace table
kind: fill_in_blank
points: 1
tags: [module-04, code-output]
blanks:
  a:
    answers: ["10 29 14 37 13"]
    match: exact
  b:
    answers: ["10 13 14 37 29"]
    match: exact
  c:
    answers: ["10 13 14 37 29"]
    match: exact
  d:
    answers: ["10"]
    match: exact
feedback:
  general: "Selection sort finds the smallest value in the unsorted remainder and swaps it into the next position. Pass 1 scans all five, finds 10, swaps it with the 29 in slot 0: `10 29 14 37 13`. Pass 2 scans slots 1-4, finds 13, swaps it with 29: `10 13 14 37 29`. Pass 3 scans slots 2-4, finds 14 - which is **already in slot 2** - so no swap happens and the row is unchanged. That row is the point of this table: a pass with no swap still costs a full scan, because the algorithm cannot know 14 is smallest without looking. That is why selection sort has no early exit and no cheap best case, unlike bubble and insertion. The comparison count never varies: 4 + 3 + 2 + 1 = 10 for five elements, which is $n(n-1)/2$."
---

Selection sort on `29 10 14 37 13`. Each pass finds the smallest value in the unsorted part and swaps it into place.

| After pass | Array |
| :-- | :-- |
| 1 | {{a}} |
| 2 | {{b}} |
| 3 | {{c}} |
| 4 | `10 13 14 29 37` |

How many comparisons did the whole sort make? {{d}}

> Give each array as five numbers separated by single spaces.
