---
id: m01-ordering-build-run-v3
title: Order the steps to build and run a program - variation 3
kind: ordering
points: 1
tags: [module-01, linux]
items:
  - "cd ~/course"
  - "mkdir lab03"
  - "cd lab03"
  - "nano queue.c"
  - "gcc -Wall queue.c -o queue"
  - "./queue"
feedback:
  general: "This one starts a level higher: you move to the course directory first, so the new folder is created in the right place rather than wherever the shell happened to be. `~` is your home directory, so `cd ~/course` works from anywhere. Then `mkdir lab03` creates the folder, and a **second** `cd` moves into it - `mkdir` does not move you, which is the step people most often leave out. Only then is there somewhere sensible to write the file. Compiling needs the source to exist, and running needs the compiler to have produced the executable, which `-o queue` names. Two details worth carrying forward. The `./` in `./queue` is not decoration: the shell searches the directories in your PATH, and the current directory is normally not one of them, so `./` says explicitly \"the file here\". And `-Wall` belongs on the compile step - warnings are a compile-time thing, and the course asks you to use it every time."
---

Put these commands in the order you would run them to move to your course directory, create a lab folder, write a C file, compile it and run it.
