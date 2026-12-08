---
id: m01-produces-ls-long-listing-v2
title: Read an ls -l long listing - variation 2
kind: fill_in_blank
points: 1
tags: [module-01, linux]
blanks:
  a:
    answers: ["-"]
    match: exact
  b:
    answers: ["rw-"]
    match: exact
  c:
    answers: ["---"]
    match: exact
  d:
    answers: ["17240"]
    match: exact
feedback:
  general: "Everything in Linux is a file, and the first character of each line says which kind: `-` for an ordinary file, `d` for a directory, `l` for a symbolic link, `s` for a socket. So `notes.txt` is marked with a plain `-`. The nine characters after it are three groups of `rwx` - owner, then group, then everyone else. `-rw-rw-r--` on `notes.txt` reads: the owner can read and write but not execute (`rw-`), which is normal for a text file - there is nothing to run. `drwx------` on `private` gives the owner everything and gives the group and the rest of the world nothing at all (`---`), which is what makes it private: on a directory `x` means permission to *enter*, so without it nobody else can even `cd` in. The number before the date is the size in bytes, so `sorter` is 17240 - much larger than the text file, because it is a compiled executable. Use `chmod` to change any of this, and `man ls` when you need an option you have not memorised."
---

You run `ls -l` and get:

```console
$ ls -l
-rw-rw-r--  1 student01  students   1274 Sep 21 14:02 notes.txt
drwx------  2 student01  students   4096 Sep 21 13:55 private
-rwxr-xr-x  1 student01  students  17240 Sep 21 14:10 sorter
```

- The single character that marks `notes.txt` as an ordinary file is {{a}}
- The three characters giving the **owner**'s permissions on `notes.txt` are {{b}}
- The three characters giving **everyone else**'s permissions on `private` are {{c}}
- The size of `sorter` in bytes is {{d}}

> Enter permission answers as three characters using `r`, `w`, `x` and `-`, exactly as they appear in the listing. Enter the size as a plain number, no commas.
