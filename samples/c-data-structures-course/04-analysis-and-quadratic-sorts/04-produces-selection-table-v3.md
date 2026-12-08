---
id: m04-produces-selection-table-v3
title: Complete the selection sort trace table - variation 3
kind: fill_in_blank
points: 1
tags: [module-04, code-output]
blanks:
  a:
    answers: ["13 25 14 35 30"]
    match: exact
  b:
    answers: ["13 14 25 35 30"]
    match: exact
  c:
    answers: ["13 14 25 35 30"]
    match: exact
  d:
    answers: ["10"]
    match: exact
feedback:
  general: "Selection sort finds the smallest value in the unsorted remainder and swaps it into the next position. Pass 1 scans all five, finds 13, swaps it with the 14 in slot 0: `13 25 14 35 30`. Pass 2 scans slots 1-4, finds 14, swaps it with 25: `13 14 25 35 30`. Pass 3 scans slots 2-4, finds 25 - which is **already in slot 2** - so no swap happens and the row is unchanged. That row is the point of this table: a pass with no swap still costs a full scan, because the algorithm cannot know 25 is smallest without looking at every remaining element. That is why selection sort has no early exit and no cheap best case, unlike bubble and insertion. Pass 4 swaps 30 and 35 to finish. The comparison count never varies with the data: 4 + 3 + 2 + 1 = 10 for five elements, which is $n(n-1)/2$. Notice that 13 and 14 started adjacent and out of order, yet selection sort took two separate passes to place them - it never compares neighbors as such, only each candidate against the current minimum."
---

Selection sort on `14 25 13 35 30`. Each pass finds the smallest value in the unsorted part and swaps it into place.

| After pass | Array |
| :-- | :-- |
| 1 | {{a}} |
| 2 | {{b}} |
| 3 | {{c}} |
| 4 | `13 14 25 30 35` |

How many comparisons did the whole sort make? {{d}}

> Give each array as five numbers separated by single spaces.
