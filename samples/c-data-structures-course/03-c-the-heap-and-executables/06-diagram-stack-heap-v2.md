---
id: m03-diagram-stack-heap-v2
title: Read a stack-and-heap diagram - variation 2
kind: multiple_select
points: 1
tags: [module-03, diagram]
choices:
  - text: "The eight doubles are destroyed when `make_row`'s frame is popped."
  - text: "`make_row` could have returned a local `double row[8];` array with the same result."
  - text: "When `make_row` returns, the block of eight doubles survives."
    correct: true
  - text: "`main`'s `data` and `make_row`'s `row` hold the same address."
    correct: true
  - text: "If `main` never calls `free(data)`, the eight doubles leak."
    correct: true
feedback:
  general: "The diagram splits memory the way the module does: named frames on the stack, anonymous blocks on the heap. `make_row`'s frame holds only the pointer `row`; the eight doubles live on the heap, so popping the frame destroys the pointer and not the data. `main` received a copy of that address into `data`, so both names referred to the same block while `make_row` was running, and `data` still does. That block will sit there until `free(data)` is called - or forever, if it is not, which is the leak. Returning a local `double row[8];` instead is the trap this whole diagram exists to prevent: that array would live *in the frame*, so returning it would hand back an address to memory that was just reclaimed. That is a dangling pointer, and it is undefined behavior rather than a reliable error - it will often appear to work, because the bytes are still sitting there until the next call overwrites them. Note the size too: eight doubles is 64 bytes on the heap, while the frame holds a single 8-byte pointer, so the picture is not to scale in any meaningful sense."
---

```c
double *make_row(int n) {
    double *row = malloc(n * sizeof(double));
    /* ... fill row ... */
    return row;
}

int main(void) {
    double *data = make_row(8);
    /* ... */
}
```

```dot
digraph mem {
  rankdir=LR;
  node [shape=record, fontname="Helvetica"];
  subgraph cluster_stack {
    label="STACK"; style=dashed; color="#666666";
    main_f [label="{main frame|<n> data | 0x7c30a8}"];
    mk_f [label="{make_row frame|<a> row | 0x7c30a8}"];
  }
  subgraph cluster_heap {
    label="HEAP"; style=dashed; color="#666666";
    blk [label="{0x7c30a8|<v> 8 doubles, anonymous}"];
  }
  main_f:n -> blk:v;
  mk_f:a -> blk:v;
}
```

Select **every** true statement.
