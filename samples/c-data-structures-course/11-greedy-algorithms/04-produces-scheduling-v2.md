---
id: m11-produces-scheduling-v2
title: Activity selection, and why the rule matters - variation 2
kind: fill_in_blank
points: 1
tags: [module-11, code-output]
blanks:
  a:
    answers: ["3"]
    match: exact
  b:
    answers: ["A C E"]
    match: exact
  c:
    answers: ["2"]
    match: exact
  d:
    answers: ["1"]
    match: exact
feedback:
  general: "The greedy rule for activity selection is **take the compatible activity that finishes earliest**, because finishing early leaves the most room for whatever comes next. On the first set: take A (ends 4); B starts at 3 and overlaps, skip; C starts at 5, take it (ends 7); D starts at 6, overlaps, skip; E starts at 8, take it. Three activities - A, C, E. The second set is there to show the rule is doing real work. Selecting by earliest finish gives Y (2-4) then Z (5-6), two activities. Selecting by earliest *start* takes X first, because it begins at 1 - and X runs all the way to 12, blocking both Y and Z, leaving just one activity. Same greedy shape, a plausible-sounding criterion, half the answer. This is exactly why a greedy algorithm's correctness has to be proved rather than assumed: the difference between a rule that works and one that does not is invisible until you find the input that breaks it, and 'earliest start' looks entirely reasonable until you meet X."
---

**Set 1.** Five activities, each with a start and finish time:

| Activity | Start | Finish |
| :-- | :-: | :-: |
| A | 1 | 4 |
| B | 3 | 5 |
| C | 5 | 7 |
| D | 6 | 10 |
| E | 8 | 11 |

Selecting greedily by **earliest finish time**, taking each activity only if it starts at or after the previous one finished:

- How many activities are selected? {{a}}
- Which ones? {{b}}

**Set 2.** A different three activities:

| Activity | Start | Finish |
| :-- | :-: | :-: |
| X | 1 | 12 |
| Y | 2 | 4 |
| Z | 5 | 6 |

- Selecting by **earliest finish time**, how many are selected? {{c}}
- Selecting by **earliest start time** instead, how many are selected? {{d}}

> Give the activity list as letters separated by single spaces.
