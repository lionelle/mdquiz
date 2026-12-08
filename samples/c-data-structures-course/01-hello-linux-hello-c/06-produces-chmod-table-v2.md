---
id: m01-produces-chmod-table-v2
title: Complete the chmod table - variation 2
kind: fill_in_blank
points: 1
tags: [module-01, linux]
blanks:
  a:
    answers: ["rwx------"]
    match: exact
  b:
    answers: ["664"]
    match: exact
  c:
    answers: ["rwx--x--x"]
    match: exact
  d:
    answers: ["440"]
    match: exact
  e:
    answers: ["r-xr-xr-x"]
    match: exact
feedback:
  general: "Each octal digit is one group - owner, then group, then everyone else - and each digit is the sum of read 4, write 2, execute 1. So 7 = 4+2+1 = rwx, 6 = 4+2 = rw-, 5 = 4+1 = r-x, 4 = r--, 1 = --x, and 0 = ---. Reading the rows: 700 is rwx------ , everything for the owner and nothing for anyone else, which is the safe default for a personal directory. rw-rw-r-- is 6 for the owner, 6 for the group and 4 for the world, so 664 - a file your group can edit and everyone can read. 711 is rwx--x--x, and that middle `1` is the interesting one: execute without read lets others run a program or enter a directory without being able to list or copy what is inside. r--r----- is 4, 4, 0 = 440, read-only for you and your group and invisible to the world - note there is no `w` anywhere, so even the owner cannot edit it without a `chmod` first. And 555 is r-xr-xr-x, readable and runnable by everyone but writable by no one, not even the owner. Remember that on a directory `x` means permission to enter it, not to run it."
---

Permissions are set with `chmod` using three octal digits: one for the **owner**, one for the **group**, and one for **everyone else**. Within each digit, read is worth 4, write 2, and execute 1.

Complete the table. Give symbolic permissions as nine characters using `r`, `w`, `x` and `-`, exactly as `ls -l` prints them.

| `chmod` argument | Permissions set |
| :-- | :-- |
| `700` | {{a}} |
| {{b}} | `rw-rw-r--` |
| `711` | {{c}} |
| {{d}} | `r--r-----` |
| `555` | {{e}} |

> Enter the octal answers as three digits with no spaces.
