---
id: m04-produces-selection-table-v2
title: Complete the selection sort trace table - variation 2
kind: fill_in_blank
points: 1
tags: [module-04, code-output]
blanks:
  a:
    answers: ["8 30 41 59 42 58"]
    match: exact
  b:
    answers: ["8 30 41 59 42 58"]
    match: exact
  c:
    answers: ["8 30 41 42 59 58"]
    match: exact
  d:
    answers: ["15"]
    match: exact
feedback:
  general: "Selection sort finds the smallest value in the unsorted remainder and swaps it into the next position. Pass 1 scans all six, finds 8, swaps it with the 42 in slot 0: `8 42 41 59 30 58`. Pass 2 scans slots 1-5, finds 30, swaps it with 42: `8 30 41 59 42 58`. Pass 3 scans slots 2-5, finds 41 - which is **already in slot 2** - so no swap happens and the row is unchanged. That row is the point of this table: a pass with no swap still costs a full scan, because the algorithm cannot know 41 is smallest without looking at every remaining element. That is why selection sort has no early exit and no cheap best case, unlike bubble and insertion. Pass 4 scans slots 3-5, finds 42, and swaps it with 59: `8 30 41 42 59 58`. Pass 5 swaps 58 and 59 to finish. The comparison count never varies with the data: 5 + 4 + 3 + 2 + 1 = 15 for six elements, which is $n(n-1)/2$."
---

Selection sort on `42 8 41 59 30 58`. Each pass finds the smallest value in the unsorted part and swaps it into place.

| After pass | Array |
| :-- | :-- |
| 1 | `8 42 41 59 30 58` |
| 2 | {{a}} |
| 3 | {{b}} |
| 4 | {{c}} |
| 5 | `8 30 41 42 58 59` |

How many comparisons did the whole sort make? {{d}}

> Give each array as six numbers separated by single spaces.
