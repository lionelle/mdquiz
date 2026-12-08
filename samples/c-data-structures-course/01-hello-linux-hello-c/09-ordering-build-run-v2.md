---
id: m01-ordering-build-run-v2
title: Order the steps to build and run a program - variation 2
kind: ordering
points: 1
tags: [module-01, linux]
items:
  - "mkdir labs"
  - "cd labs"
  - "nano sum.c"
  - "gcc -Wall sum.c -o sum"
  - "./sum"
feedback:
  general: "Each step needs the one before it to have happened. `mkdir` creates the directory, `cd` moves into it so everything after lands in the right place, and only then is there somewhere sensible to write the file. Compiling needs the source to exist, and running needs the compiler to have produced the executable - which is what `-o sum` names it. Two details worth noticing. The `./` in `./sum` is not decoration: the shell searches the directories in your PATH, and the current directory is normally not one of them, so `./` says explicitly \"the file here\". And `-Wall` belongs on the compile step, not the run step - warnings are a compile-time thing, and the course asks you to use it every time."
---

Put these commands in the order you would run them to create a project directory, write a C file, compile it and run it.
