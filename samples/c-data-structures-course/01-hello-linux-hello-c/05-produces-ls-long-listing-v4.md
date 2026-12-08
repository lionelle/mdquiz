---
id: m01-produces-ls-long-listing-v4
title: Read an ls -l long listing - variation 4
kind: fill_in_blank
points: 1
tags: [module-01, linux]
blanks:
  a:
    answers: ["d"]
    match: exact
  b:
    answers: ["--x"]
    match: exact
  c:
    answers: ["r--"]
    match: exact
  d:
    answers: ["512"]
    match: exact
feedback:
  general: "The first character of each line says what kind of file it is: `-` for an ordinary file, `d` for a directory, `l` for a symbolic link, `s` for a socket. `team` is a directory, so it is marked `d`. The nine characters after the type are three groups of `rwx` - owner, then group, then everyone else. On `secret_tool` (`-rwx--x--x`) the group gets `--x`: execute but **not** read. That is a real and deliberate combination - it lets people run the program without being able to copy or inspect the binary. On `key.pem` (`-r--r-----`) even the owner only gets `r--`, read with no write, which is how you protect a file from your own careless `>` redirect; the owner can always `chmod` it back, so this is a guard rail rather than a lock. The number before the date is the size in bytes, so `key.pem` is 512. Notice the pattern across the three lines: permissions get narrower as the content gets more sensitive, and `team` at `rwxrwx---` is the classic \"shared within the group, invisible to everyone else\" directory."
---

You run `ls -l` and get:

```console
$ ls -l
-rwx--x--x  1 student01  students  9128 Nov  2 11:47 secret_tool
drwxrwx---  4 student01  students  4096 Nov  2 11:30 team
-r--r-----  1 student01  students   512 Nov  2 11:22 key.pem
```

- The single character that marks `team` as a directory is {{a}}
- The three characters giving the **group**'s permissions on `secret_tool` are {{b}}
- The three characters giving the **owner**'s permissions on `key.pem` are {{c}}
- The size of `key.pem` in bytes is {{d}}

> Enter permission answers as three characters using `r`, `w`, `x` and `-`, exactly as they appear in the listing. Enter the size as a plain number, no commas.
