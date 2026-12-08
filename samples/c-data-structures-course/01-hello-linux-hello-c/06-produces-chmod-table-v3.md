---
id: m01-produces-chmod-table-v3
title: Complete the chmod table - variation 3
kind: fill_in_blank
points: 1
tags: [module-01, linux]
blanks:
  a:
    answers: ["rw-r-----"]
    match: exact
  b:
    answers: ["775"]
    match: exact
  c:
    answers: ["r--r--r--"]
    match: exact
  d:
    answers: ["764"]
    match: exact
  e:
    answers: ["--x--x--x"]
    match: exact
feedback:
  general: "Each octal digit is one group - owner, then group, then everyone else - and each digit is the sum of read 4, write 2, execute 1. So 7 = 4+2+1 = rwx, 6 = 4+2 = rw-, 5 = 4+1 = r-x, 4 = r--, 1 = --x, and 0 = ---. Reading the rows: 640 is rw-r----- , which you write and your group reads, with the rest of the world shut out. rwxrwxr-x is 7, 7, 5 = 775, the usual mode for a directory a team shares. 444 is r--r--r-- , read-only for absolutely everyone including you - a useful way to stop yourself overwriting something by accident, and easily undone with another `chmod`. rwxrw-r-- is 7, 6, 4 = 764, which is worth reading digit by digit because all three groups differ. And 111 is --x--x--x, execute with no read at all: legal, occasionally used to hide a script's contents while still allowing it to run, though anyone who can run it can usually work out what it does. Remember that on a directory `x` means permission to enter it, not to run it."
---

Permissions are set with `chmod` using three octal digits: one for the **owner**, one for the **group**, and one for **everyone else**. Within each digit, read is worth 4, write 2, and execute 1.

Complete the table. Give symbolic permissions as nine characters using `r`, `w`, `x` and `-`, exactly as `ls -l` prints them.

| `chmod` argument | Permissions set |
| :-- | :-- |
| `640` | {{a}} |
| {{b}} | `rwxrwxr-x` |
| `444` | {{c}} |
| {{d}} | `rwxrw-r--` |
| `111` | {{e}} |

> Enter the octal answers as three digits with no spaces.
