---
id: m01-produces-chmod-table
title: Complete the chmod table
kind: fill_in_blank
points: 1
tags: [module-01, linux]
blanks:
  a:
    answers: ["rwxrwxrwx"]
    match: exact
  b:
    answers: ["644"]
    match: exact
  c:
    answers: ["rwxr-xr-x"]
    match: exact
  d:
    answers: ["750"]
    match: exact
  e:
    answers: ["rw-------"]
    match: exact
feedback:
  general: "Each octal digit is one group - owner, then group, then everyone else - and each digit is the sum of read 4, write 2, execute 1. So 7 = 4+2+1 = rwx, 6 = 4+2 = rw-, 5 = 4+1 = r-x, 4 = r--, and 0 = ---. Reading the rows: 777 is rwxrwxrwx (everyone can do everything, which is almost never what you want); rw-r--r-- is 6 for the owner and 4 twice, so 644 - the usual mode for a plain file you wrote; 755 is rwxr-xr-x, the usual mode for a program or a directory others need to enter; rwxr-x--- is 7, 5, 0 = 750, which shuts the rest of the world out entirely; and 600 is rw------- , readable and writable only by you. Remember that on a directory `x` means permission to enter it, not to run it."
---

Permissions are set with `chmod` using three octal digits: one for the **owner**, one for the **group**, and one for **everyone else**. Within each digit, read is worth 4, write 2, and execute 1.

Complete the table. Give symbolic permissions as nine characters using `r`, `w`, `x` and `-`, exactly as `ls -l` prints them.

| `chmod` argument | Permissions set |
| :-- | :-- |
| `777` | {{a}} |
| {{b}} | `rw-r--r--` |
| `755` | {{c}} |
| {{d}} | `rwxr-x---` |
| `600` | {{e}} |

> Enter the octal answers as three digits with no spaces.
