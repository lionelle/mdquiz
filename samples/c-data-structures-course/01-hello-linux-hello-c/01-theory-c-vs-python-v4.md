---
id: m01-theory-c-vs-python-v4
title: C compared to the language you already know - variation 4
kind: multiple_select
points: 1
tags: [module-01, theory]
choices:
  - text: "Array bounds are checked as the program runs, so reading past the end of an array raises an error."
  - text: "`main` returning a non-zero value signals that the program did **not** finish successfully."
    correct: true
  - text: "`printf` appends a newline to the end of its output automatically."
  - text: "The compiler produces an executable that the processor runs directly, with no interpreter present at run time."
    correct: true
  - text: "Two variables may not share a name within the same scope."
    correct: true
feedback:
  general: "The bounds statement is the important false one. C does **no** bounds checking whatsoever - `arr[50]` on a 10-element array compiles cleanly, runs, and reads or writes whatever memory happens to sit there. There is no error to catch; the program simply carries on with corrupted state, which is why this course spends so long on memory. `printf` is the other false one: it prints exactly the characters you give it, so a missing `\\n` runs the next output onto the same line. That is deliberate - it lets you build a line from several calls. The true statements: `main`'s `int` return is the program's exit status, where `0` means success and anything else means failure (the shell reads it as `$?`). Compilation produces machine code for this processor, so there is no interpreter in the picture at run time - that is where C's speed comes from, and why an executable built here does not run on a different architecture. And names must be unique within a scope, though an inner block may shadow an outer name."
---

Select **every** statement that is true of C.
