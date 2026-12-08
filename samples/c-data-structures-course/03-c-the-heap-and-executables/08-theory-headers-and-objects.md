---
id: m03-theory-headers-and-objects
title: Header files, object files and linking
kind: multiple_select
points: 1
tags: [module-03, theory]
choices:
  - text: "A header file typically holds function prototypes, struct type definitions, constants and macros."
    correct: true
  - text: "Object files let you rebuild only the source file you changed, instead of the whole program."
    correct: true
  - text: "Assembly is specific to the processor architecture, so the same C file produces different assembly on x86 and ARM."
    correct: true
  - text: "The linker resolves references between object files and shared libraries."
    correct: true
  - text: "An object file is ready to run on its own."
feedback:
  general: "Headers are the interface: prototypes, type definitions, constants, macros - the things other files need to know about, kept separate from the implementation in the `.c` file. The object stage is a build optimization with a real payoff on a large program: change one file and only that file is recompiled and relinked, rather than the whole tree. Assembly sits below C and above machine code, and it is written against a specific instruction set - x86 and ARM are different architectures, so the same C produces different assembly. Linking is the final stage: it stitches objects together, resolves the references each one left dangling, pulls in shared libraries, and emits the executable. Which is exactly why an object file is **not** ready to run on its own - it still has **unresolved references**, and until the linker fixes those there is nothing to run."
---

Select **every** true statement.
