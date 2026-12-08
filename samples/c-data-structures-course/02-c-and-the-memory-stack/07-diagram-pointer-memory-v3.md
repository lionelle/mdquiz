---
id: m02-diagram-pointer-memory-v3
title: Read a pointer from a memory diagram - variation 3
kind: multiple_select
points: 1
tags: [module-02, diagram]
choices:
  - text: "Changing `votes` to 200 directly would leave `*vp` still reading 118."
  - text: "`vp` holds 118."
  - text: "`vp` and `&votes` are the same value."
    correct: true
  - text: "`&vp` is the address of `vp` itself, which is a different location from `&votes`."
    correct: true
  - text: "`*vp` evaluates to 118."
    correct: true
feedback:
  general: "The arrow in the diagram is the whole idea: `vp` does not contain 118, it contains 0x7ffe9a20 - the address where 118 lives. That is the same value `&votes` produces, which is why `int *vp = &votes;` is how the arrow got drawn, and `*vp` means \"follow the arrow\", giving 118. Changing `votes` directly does **not** leave `*vp` reading 118, and that is the most useful false one. A pointer is not a snapshot; it holds an address, and the value at that address is read **each time** you dereference. So `votes = 200;` and `*vp = 200;` do exactly the same thing to exactly the same four bytes, and after either one `*vp` reads 200. There is only one 118 in this picture, and both names reach it. The other false statement is the classic mix-up - `vp` holds an address, not the value. And `&vp` is a third thing again: `vp` is itself a variable with its own slot in the frame, so its address is where the arrow *starts*, not where it ends."
---

```c
int votes = 118;
int *vp = &votes;
```

```dot
digraph mem {
  rankdir=LR;
  node [shape=record, fontname="Helvetica"];
  vp [label="{vp | 0x7ffe9a20}"];
  vo [label="{votes | 118}"];
  vp -> vo [label="  points to"];
  labelloc="b";
  label="votes lives at address 0x7ffe9a20";
}
```

Select **every** true statement.
