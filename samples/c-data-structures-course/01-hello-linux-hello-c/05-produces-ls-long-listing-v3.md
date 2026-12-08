---
id: m01-produces-ls-long-listing-v3
title: Read an ls -l long listing - variation 3
kind: fill_in_blank
points: 1
tags: [module-01, linux]
blanks:
  a:
    answers: ["l"]
    match: exact
  b:
    answers: ["r--"]
    match: exact
  c:
    answers: ["r-x"]
    match: exact
  d:
    answers: ["2048"]
    match: exact
feedback:
  general: "The first character of each line says what kind of file it is: `-` for an ordinary file, `d` for a directory, `l` for a symbolic link, `s` for a socket. `latest` is a symlink, so it is marked `l`, and the `-> report.md` on the end tells you what it points at. The nine characters after the type are three groups of `rwx` - owner, then group, then everyone else. On `report.md` (`-rw-r--r--`) the group gets `r--`: read only, no writing. On `build` (`drwxr-xr-x`) everyone else gets `r-x`, and on a directory that combination is what lets someone both list it (`r`) and enter it (`x`) - the two are separate permissions, and having `r` without `x` gives you a name listing you cannot actually descend into. The number before the date is the size in bytes, so `report.md` is 2048. One detail worth noticing: `latest` reports a size of 9, not the size of `report.md`. A symlink's size is the length of the path it stores, and `report.md` is exactly 9 characters."
---

You run `ls -l` and get:

```console
$ ls -l
lrwxrwxrwx  1 student01  students     9 Oct  5 08:14 latest -> report.md
-rw-r--r--  1 student01  students  2048 Oct  5 08:12 report.md
drwxr-xr-x  3 student01  students  4096 Oct  5 08:01 build
```

- The single character that marks `latest` as a symbolic link is {{a}}
- The three characters giving the **group**'s permissions on `report.md` are {{b}}
- The three characters giving **everyone else**'s permissions on `build` are {{c}}
- The size of `report.md` in bytes is {{d}}

> Enter permission answers as three characters using `r`, `w`, `x` and `-`, exactly as they appear in the listing. Enter the size as a plain number, no commas.
