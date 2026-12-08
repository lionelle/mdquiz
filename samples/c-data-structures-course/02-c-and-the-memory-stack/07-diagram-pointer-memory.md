---
id: m02-diagram-pointer-memory
title: Read a pointer from a memory diagram
kind: multiple_select
points: 1
tags: [module-02, diagram]
choices:
  - text: "`*ptr` evaluates to 42."
    correct: true
  - text: "`ptr` and `&number` hold the same value."
    correct: true
  - text: "Writing `*ptr = 7;` changes `number` to 7."
    correct: true
  - text: "`ptr` holds 42."
  - text: "Writing `ptr = 7;` would change `number` to 7."
feedback:
  general: "The arrow in the diagram is the whole idea: `ptr` does not contain 42, it contains 0x7ffd32e4 - the address where 42 lives. That is the same value `&number` produces, which is why `int *ptr = &number;` is how the arrow got drawn. `*ptr` means \"follow the arrow\", so reading it gives 42 and assigning to it (`*ptr = 7;`) reaches back and overwrites `number` itself. The two false statements are the two classic mix-ups. `ptr` holds an address, not the value. And `ptr = 7;` without the star would not follow the arrow at all - it would overwrite the address, pointing `ptr` at memory location 7, which your program almost certainly does not own."
---

```c
int number = 42;
int *ptr = &number;
```

```dot
digraph mem {
  rankdir=LR;
  node [shape=record, fontname="Helvetica"];
  ptr [label="{ptr | 0x7ffd32e4}"];
  num [label="{number | 42}"];
  ptr -> num [label="  points to"];
  labelloc="b";
  label="number lives at address 0x7ffd32e4";
}
```

Select **every** true statement.
