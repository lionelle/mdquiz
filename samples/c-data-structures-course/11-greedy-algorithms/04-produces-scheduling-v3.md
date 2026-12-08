---
id: m11-produces-scheduling-v3
title: Activity selection, and why the rule matters - variation 3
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
    answers: ["B E"]
    match: exact
feedback:
  general: "The greedy rule is **take the compatible activity that finishes earliest**, because finishing early leaves the most room for whatever comes next. Sorting by finish time gives A (5), B (8), C (9), D (12), E (13): take A; B starts at 1, before A ends, skip; C starts at 6, take it (ends 9); D starts at 7, overlaps, skip; E starts at 10, take it. Three activities - A, C, E. This set is unusual because the *same* five activities also expose the failure of the alternative rule, with no second table needed. Selecting by earliest **start** time takes B first, since it begins at 1 - and B runs to 8, which blocks both A and C, leaving only E. Two activities instead of three. That is the whole lesson in one input: 'start as soon as possible' sounds like the obvious way to fit more in, and it is wrong, because an activity that starts early may also run long. Only the finish time tells you when the resource is free again, which is why the proof of correctness is built on it."
---

Five activities, each with a start and finish time:

| Activity | Start | Finish |
| :-- | :-: | :-: |
| A | 2 | 5 |
| B | 1 | 8 |
| C | 6 | 9 |
| D | 7 | 12 |
| E | 10 | 13 |

Taking each activity only if it starts at or after the previously selected one finished:

- Selecting by **earliest finish time**, how many activities are selected? {{a}}
- Which ones? {{b}}
- Selecting by **earliest start time** instead, how many are selected? {{c}}
- Which ones? {{d}}

> Give each activity list as letters separated by single spaces.
