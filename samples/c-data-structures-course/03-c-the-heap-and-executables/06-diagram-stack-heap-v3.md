---
id: m03-diagram-stack-heap-v3
title: Read a stack-and-heap diagram - variation 3
kind: multiple_select
points: 1
tags: [module-03, diagram]
choices:
  - text: "There are two separate blocks of 3 ints on the heap, one per pointer."
  - text: "`free(a); free(b);` would be correct, releasing the block twice over."
  - text: "`a` and `b` refer to the same block, so writing through `a` changes what `b` sees."
    correct: true
  - text: "Calling `free(a)` and then `free(b)` is a double free, because both name the same block."
    correct: true
  - text: "Only one `malloc` happened, so only one `free` is needed."
    correct: true
feedback:
  general: "Look at the arrows rather than the names: there is **one** block on the heap and **two** pointers aimed at it. That situation is called aliasing, and it arises the moment you write `int *b = a;` - the assignment copies the address, not the data, so no new memory is involved. Everything else follows. Writing `a[0] = 99` changes the same three ints `b` can see, because there is only one set of three ints. And the block must be freed exactly **once**: `free(a)` releases it, at which point `b` is a dangling pointer aimed at memory the allocator has taken back, so `free(b)` afterwards is a double free - undefined behavior that typically corrupts the allocator's bookkeeping and crashes somewhere unrelated later. This is the counterpart to the leak: a leak is a block with no pointer, and this is one block with too many. The rule that covers both is to decide, when you write the `malloc`, which single pointer *owns* the block and is responsible for freeing it; the others are borrowers."
---

```c
int *a = malloc(3 * sizeof(int));
int *b = a;
```

```dot
digraph mem {
  rankdir=LR;
  node [shape=record, fontname="Helvetica"];
  subgraph cluster_stack {
    label="STACK"; style=dashed; color="#666666";
    f [label="{main frame|<p> a | 0x91b400|<q> b | 0x91b400}"];
  }
  subgraph cluster_heap {
    label="HEAP"; style=dashed; color="#666666";
    blk [label="{0x91b400|<v> 3 ints, anonymous}"];
  }
  f:p -> blk:v;
  f:q -> blk:v;
}
```

Select **every** true statement.
