---
id: m04-produces-selection-table-v4
title: Complete the selection sort trace table - variation 4
kind: fill_in_blank
points: 1
tags: [module-04, code-output]
blanks:
  a:
    answers: ["27 31 63 47 36 54"]
    match: exact
  b:
    answers: ["27 31 36 47 63 54"]
    match: exact
  c:
    answers: ["27 31 36 47 63 54"]
    match: exact
  d:
    answers: ["15"]
    match: exact
feedback:
  general: "Selection sort finds the smallest value in the unsorted remainder and swaps it into the next position. Pass 1 scans all six, finds 27, swaps it with the 63 in slot 0: `27 36 63 47 31 54`. Pass 2 scans slots 1-5, finds 31, swaps it with 36: `27 31 63 47 36 54`. Pass 3 scans slots 2-5, finds 36, swaps it with 63: `27 31 36 47 63 54`. Pass 4 scans slots 3-5, finds 47 - which is **already in slot 3** - so no swap happens and the row is unchanged. That row is the point of this table: a pass with no swap still costs a full scan, because the algorithm cannot know 47 is smallest without looking at every remaining element. That is why selection sort has no early exit and no cheap best case, unlike bubble and insertion. Pass 5 swaps 54 and 63 to finish. The comparison count never varies with the data: 5 + 4 + 3 + 2 + 1 = 15 for six elements, which is $n(n-1)/2$. Watch the 63 across the trace - it is swapped away from slot 0, sits in the middle for two passes, and only reaches the end at the very last step. Selection sort moves values a long way, and that is exactly why it is not stable."
---

Selection sort on `63 36 27 47 31 54`. Each pass finds the smallest value in the unsorted part and swaps it into place.

| After pass | Array |
| :-- | :-- |
| 1 | `27 36 63 47 31 54` |
| 2 | {{a}} |
| 3 | {{b}} |
| 4 | {{c}} |
| 5 | `27 31 36 47 54 63` |

How many comparisons did the whole sort make? {{d}}

> Give each array as six numbers separated by single spaces.
