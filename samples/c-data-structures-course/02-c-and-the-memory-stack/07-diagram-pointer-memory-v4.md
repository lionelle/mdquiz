---
id: m02-diagram-pointer-memory-v4
title: Read a pointer from a memory diagram - variation 4
kind: multiple_select
points: 1
tags: [module-02, diagram]
choices:
  - text: "`lp` holds `'K'`."
  - text: "Because a `char` is one byte, `lp` is one byte too."
  - text: "`*lp` evaluates to `'K'`."
    correct: true
  - text: "Writing `*lp = 'Z';` changes `letter` to `'Z'`."
    correct: true
  - text: "`sizeof(lp)` is 8, while `sizeof(*lp)` is 1."
    correct: true
feedback:
  general: "The arrow in the diagram is the whole idea: `lp` does not contain `'K'`, it contains 0x7ffc55e8 - the address where `'K'` lives. `*lp` means \"follow the arrow\", so reading it gives `'K'` and assigning to it (`*lp = 'Z';`) reaches back and overwrites `letter` itself. The size statement is the one worth the most here. **Every pointer is 8 bytes on a 64-bit system, whatever it points at**, because a pointer stores an address and addresses are all the same width. So `sizeof(lp)` is 8 even though `sizeof(*lp)` - the size of the thing at the other end - is 1. The pointer is *eight times larger* than the character it points at, which is a good antidote to thinking of `char *` as a small type. That also explains the second false statement, and the first is the classic mix-up: `lp` holds an address, not the value. What the pointed-at type actually decides is not the pointer's size but how many bytes a dereference reads, and how far `lp + 1` moves - one byte for a `char`, four for an `int`."
---

```c
char letter = 'K';
char *lp = &letter;
```

On this **64-bit** system a memory address is 64 bits wide.

```dot
digraph mem {
  rankdir=LR;
  node [shape=record, fontname="Helvetica"];
  lp [label="{lp | 0x7ffc55e8}"];
  le [label="{letter | 'K'}"];
  lp -> le [label="  points to"];
  labelloc="b";
  label="letter lives at address 0x7ffc55e8";
}
```

Select **every** true statement.
