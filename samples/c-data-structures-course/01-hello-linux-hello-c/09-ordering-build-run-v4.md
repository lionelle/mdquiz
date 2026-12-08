---
id: m01-ordering-build-run-v4
title: Order the steps to build and run a program - variation 4
kind: ordering
points: 1
tags: [module-01, linux]
items:
  - "pwd"
  - "mkdir project04"
  - "cd project04"
  - "nano bst.c"
  - "gcc -Wall bst.c -o bst"
  - "./bst"
feedback:
  general: "`pwd` comes first because it answers the question every other step depends on: *where am I?* It changes nothing, which is exactly why it is safe to run before you create anything - checking your location before `mkdir` is how you avoid scattering folders across your home directory. After that the order is forced. `mkdir project04` creates the folder, `cd project04` moves into it (`mkdir` does not move you), and only then is there somewhere sensible to write the file. Compiling needs the source to exist, and running needs the compiler to have produced the executable, which `-o bst` names. Two details worth carrying forward. The `./` in `./bst` is not decoration: the shell searches the directories in your PATH, and the current directory is normally not one of them, so `./` says explicitly \"the file here\". And `-Wall` belongs on the compile step - warnings are a compile-time thing, and the course asks you to use it every time."
---

Put these commands in the order you would run them to check where you are, create a project folder, write a C file, compile it and run it.
