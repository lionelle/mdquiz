---
id: m03-diagram-stack-heap
title: Read a stack-and-heap diagram
kind: multiple_select
points: 1
tags: [module-03, diagram]
choices:
  - text: "When `build` returns, the block of five integers survives."
    correct: true
  - text: "`main`'s `nums` and `build`'s `a` hold the same address."
    correct: true
  - text: "If `main` never calls `free(nums)`, the five integers leak."
    correct: true
  - text: "The five integers are destroyed when `build`'s frame is popped."
  - text: "`build` could have returned a local `int a[5];` array with the same result."
feedback:
  general: "The diagram splits memory the way the module does: named frames on the stack, anonymous blocks on the heap. `build`'s frame holds only the pointer `a`; the five integers live on the heap, so popping the frame destroys the pointer and not the data. `main` received a copy of that address into `nums`, so both names referred to the same block while `build` was running, and `nums` still does. That block will sit there until `free(nums)` is called - or forever, if it is not, which is the leak. Returning a local `int a[5];` instead is the trap this whole diagram exists to prevent: that array would live *in the frame*, so returning it would hand back an address to memory that was just reclaimed. That is a dangling pointer, and it is undefined behavior rather than a reliable error."
---

```c
int *build(int n) {
    int *a = malloc(n * sizeof(int));
    /* ... fill a ... */
    return a;
}

int main(void) {
    int *nums = build(5);
    /* ... */
}
```

```dot
digraph mem {
  rankdir=LR;
  node [shape=record, fontname="Helvetica"];
  subgraph cluster_stack {
    label="STACK"; style=dashed; color="#666666";
    main_f [label="{main frame|<n> nums | 0x55a1c0}"];
    build_f [label="{build frame|<a> a | 0x55a1c0}"];
  }
  subgraph cluster_heap {
    label="HEAP"; style=dashed; color="#666666";
    blk [label="{0x55a1c0|<v> 5 ints, anonymous}"];
  }
  main_f:n -> blk:v;
  build_f:a -> blk:v;
}
```

Select **every** true statement.
