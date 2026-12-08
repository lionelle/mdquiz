---
id: m01-produces-ls-long-listing
title: Read an ls -l long listing
kind: fill_in_blank
points: 1
tags: [module-01, linux]
blanks:
  a:
    answers: ["d"]
    match: exact
  b:
    answers: ["rwx"]
    match: exact
  c:
    answers: ["r-x"]
    match: exact
  d:
    answers: ["8432"]
    match: exact
feedback:
  general: "Everything in Linux is a file, and the first character of each line says which kind: `-` for an ordinary file, `d` for a directory, `l` for a symbolic link, `s` for a socket. The nine characters after it are three groups of `rwx` - owner, then group, then everyone else. So `-rwxr-xr--` on `a.out` reads: owner can read, write and execute (`rwx`); the group can read and execute but not write (`r-x`); everyone else can only read (`r--`). On a directory, `x` means you are allowed to enter it, which is why `src` gives the owner `rwx` but the world nothing at all. The number before the date is the size in bytes. Use `chmod` to change any of this, and `man ls` when you need an option you have not memorised."
---

You run `ls -l` and get:

```console
$ ls -l
-rwxr-xr--  1 student01  students  8432 Sep 14 09:31 a.out
drwxr-x---  2 student01  students  4096 Sep 14 09:28 src
```

- The single character that marks `src` as a directory is {{a}}
- The three characters giving the **owner**'s permissions on `a.out` are {{b}}
- The three characters giving the **group**'s permissions on `a.out` are {{c}}
- The size of `a.out` in bytes is {{d}}

> Enter permission answers as three characters using `r`, `w`, `x` and `-`, exactly as they appear in the listing. Enter the size as a plain number, no commas.
