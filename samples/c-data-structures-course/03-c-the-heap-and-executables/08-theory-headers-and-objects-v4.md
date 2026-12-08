---
id: m03-theory-headers-and-objects-v4
title: Header files, object files and linking - variation 4
kind: multiple_select
points: 1
tags: [module-03, theory]
choices:
  - text: "An object file is ready to run on its own."
  - text: "A header file typically holds function prototypes, struct type definitions, constants and macros."
    correct: true
  - text: "The same function name may be defined in two different `.c` files of one program, as long as the files do not include each other."
  - text: "Assembly sits between C and machine code, and is specific to the processor architecture."
    correct: true
  - text: "The linker pulls in the standard library, which is how `printf` ends up in your executable."
    correct: true
feedback:
  general: "Headers are the interface - prototypes, type definitions, constants and macros, the things other files need to know about - kept separate from the implementation in the `.c` file. Assembly is the readable layer just above machine code, written against a specific instruction set, which is why the same C file yields different assembly on x86 and ARM. And the linker is what makes `printf` work: you supplied a declaration by including `stdio.h`, but the compiled code for `printf` lives in the C standard library, and the linker is the stage that finds it and stitches it in. The two false statements are both about uniqueness and completeness. An object file still contains **unresolved references** - it is not runnable no matter how finished the code looks, which is precisely what the link stage exists to fix. And C has a single global namespace for function names: defining `helper` in two `.c` files of the same program is a duplicate-symbol error at link time whether or not those files ever heard of each other, because the linker sees all the objects at once. That is what `static` is for - it confines a definition to its own file, letting two files each have a private `helper`."
---

Select **every** true statement.
