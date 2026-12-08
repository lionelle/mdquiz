---
id: m01-produces-chmod-table-v4
title: Complete the chmod table - variation 4
kind: fill_in_blank
points: 1
tags: [module-01, linux]
blanks:
  a:
    answers: ["rw-rw-rw-"]
    match: exact
  b:
    answers: ["700"]
    match: exact
  c:
    answers: ["r-xr-----"]
    match: exact
  d:
    answers: ["655"]
    match: exact
  e:
    answers: ["------rwx"]
    match: exact
feedback:
  general: "Each octal digit is one group - owner, then group, then everyone else - and each digit is the sum of read 4, write 2, execute 1. So 7 = 4+2+1 = rwx, 6 = 4+2 = rw-, 5 = 4+1 = r-x, 4 = r--, and 0 = ---. Reading the rows: 666 is rw-rw-rw- , writable by anyone on the system, which is almost never what you want. rwx------ is 7, 0, 0 = 700. 540 is r-xr----- : the owner can read and run it, the group can only read it, and the world gets nothing. rw-r-xr-x is 6, 5, 5 = 655, and it is worth noticing that this one is odd - the owner cannot execute a file that everyone else can, which is legal but almost certainly a mistake. And 007 is ------rwx, the reverse of 700: nothing for you, nothing for your group, everything for the rest of the world. That last one is a good check on whether you are really reading the digits positionally rather than pattern-matching, and it is exactly the kind of mode you never want to set by accident. Remember that on a directory `x` means permission to enter it, not to run it."
---

Permissions are set with `chmod` using three octal digits: one for the **owner**, one for the **group**, and one for **everyone else**. Within each digit, read is worth 4, write 2, and execute 1.

Complete the table. Give symbolic permissions as nine characters using `r`, `w`, `x` and `-`, exactly as `ls -l` prints them.

| `chmod` argument | Permissions set |
| :-- | :-- |
| `666` | {{a}} |
| {{b}} | `rwx------` |
| `540` | {{c}} |
| {{d}} | `rw-r-xr-x` |
| `007` | {{e}} |

> Enter the octal answers as three digits with no spaces.
