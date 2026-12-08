---
id: m03-diagram-stack-heap-v4
title: Read a stack-and-heap diagram - variation 4
kind: multiple_select
points: 1
tags: [module-03, diagram]
choices:
  - text: "`p` can still be used to read the block, because the bytes have not been overwritten yet."
  - text: "The diagram shows a memory leak."
  - text: "`p` is a dangling pointer: it holds an address the program no longer owns."
    correct: true
  - text: "Setting `p = NULL;` right after the `free` would make an accidental second `free(p)` harmless."
    correct: true
  - text: "Dereferencing `p` now is undefined behavior, even if it happens to print the old value."
    correct: true
feedback:
  general: "This is the state immediately after `free(p)`, and the diagram is drawn to make the awkward part visible: the pointer still holds 0x4d2b80, but the block at that address has been returned to the allocator and is marked available. That is a **dangling** pointer - the opposite failure from a leak, which is why calling this diagram a memory leak is wrong. A leak is a block with no pointer; this is a pointer with no block. Nothing has been lost or left reserved here, so there is nothing to leak. The claim that `p` can still be read because the bytes have not been overwritten yet is the tempting one, and it is exactly the reasoning that makes use-after-free so hard to debug. The old bytes usually *are* still sitting there, so reading `p[0]` often prints what you expect and the program appears fine. But the memory is no longer yours: the allocator may have written its own bookkeeping into it, and the very next `malloc` anywhere in the program may hand those same bytes to someone else. It is undefined behavior from the instant of the `free`, not from the instant the values change. Writing `p = NULL;` straight after freeing costs nothing and buys two things: dereferencing it now fails immediately and obviously rather than silently, and `free(NULL)` is defined to do nothing, so a second `free` becomes harmless instead of catastrophic."
---

```c
int *p = malloc(4 * sizeof(int));
/* ... use p ... */
free(p);
/* <-- the diagram shows memory here */
```

```dot
digraph mem {
  rankdir=LR;
  node [shape=record, fontname="Helvetica"];
  subgraph cluster_stack {
    label="STACK"; style=dashed; color="#666666";
    f [label="{main frame|<p> p | 0x4d2b80}"];
  }
  subgraph cluster_heap {
    label="HEAP"; style=dashed; color="#666666";
    blk [label="{0x4d2b80|<v> returned to the allocator}" style=dashed color="#999999"];
  }
  f:p -> blk:v [style=dashed color="#999999" label="  no longer owned"];
}
```

Select **every** true statement.
