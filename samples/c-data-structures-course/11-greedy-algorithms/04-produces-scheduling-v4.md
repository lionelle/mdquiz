---
id: m11-produces-scheduling-v4
title: Activity selection, and why the rule matters - variation 4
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
  general: "The greedy rule is **take the compatible activity that finishes earliest**. On the first set: take A (0-2); B starts at 1, before A ends, skip; C starts at 3, take it (ends 5); D starts at 4, overlaps, skip; E starts at 6, take it. Three activities - A, C, E. Note that C ends at 5 and E starts at 6, so there is an idle gap between them - greedy does not try to pack activities tightly, and a gap is not evidence that something was missed. The second set shows the alternative rule failing badly. By earliest finish you take N (3-6) then O (7-9), two activities. By earliest **start** you take M, which begins at 1 and runs to 20, blocking everything else and leaving one. M is the pathological case that any 'earliest start' rule walks straight into: a single long activity that starts first. That is what a counter-example looks like, and finding one is all it takes to disprove a greedy rule - whereas proving the earliest-finish rule correct requires an argument covering every possible input, which is why Module 12 follows this one."
---

**Set 1.** Five activities, each with a start and finish time:

| Activity | Start | Finish |
| :-- | :-: | :-: |
| A | 0 | 2 |
| B | 1 | 6 |
| C | 3 | 5 |
| D | 4 | 9 |
| E | 6 | 8 |

Selecting greedily by **earliest finish time**, taking each activity only if it starts at or after the previous one finished:

- How many activities are selected? {{a}}
- Which ones? {{b}}

**Set 2.** A different three activities:

| Activity | Start | Finish |
| :-- | :-: | :-: |
| M | 1 | 20 |
| N | 3 | 6 |
| O | 7 | 9 |

- Selecting by **earliest finish time**, how many are selected? {{c}}
- Selecting by **earliest start time** instead, how many are selected? {{d}}

> Give the activity list as letters separated by single spaces.
