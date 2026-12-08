---
id: m02-diagram-pointer-memory-v2
title: Read a pointer from a memory diagram - variation 2
kind: multiple_select
points: 1
tags: [module-02, diagram]
choices:
  - text: "`pp` holds 19.99."
  - text: "`*pp` evaluates to 19.99."
    correct: true
  - text: "`pp` holds 0x7ffd1c40, which is the same value `&price` produces."
    correct: true
  - text: "After `*pp = 5.0;`, reading `price` gives 5.0."
    correct: true
  - text: "`&pp` and `pp` hold the same value."
feedback:
  general: "The arrow in the diagram is the whole idea: `pp` does not contain 19.99, it contains 0x7ffd1c40 - the address where 19.99 lives. That is the same value `&price` produces, which is why `double *pp = &price;` is how the arrow got drawn. `*pp` means \"follow the arrow\", so reading it gives 19.99 and assigning to it (`*pp = 5.0;`) reaches back and overwrites `price` itself. The two false statements are the two classic mix-ups. `pp` holds an address, not the value. And `&pp` is **not** the same as `pp`: `pp` is itself a variable sitting somewhere in memory, so it has its own address, and that address is where the arrow *starts* rather than where it ends. Drawing both boxes, as this diagram does, is the reliable way to keep them apart - the moment you collapse the pointer into the thing it points at, expressions like `&pp` stop making sense."
---

```c
double price = 19.99;
double *pp = &price;
```

```dot
digraph mem {
  rankdir=LR;
  node [shape=record, fontname="Helvetica"];
  pp [label="{pp | 0x7ffd1c40}"];
  pr [label="{price | 19.99}"];
  pp -> pr [label="  points to"];
  labelloc="b";
  label="price lives at address 0x7ffd1c40";
}
```

Select **every** true statement.
