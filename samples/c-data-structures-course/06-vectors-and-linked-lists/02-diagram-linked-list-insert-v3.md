---
id: m06-diagram-linked-list-insert-v3
title: Insert a node into a singly linked list - variation 3
kind: multiple_select
points: 1
tags: [module-06, diagram]
choices:
  - text: "The same splice into a **vector** at the same position would move no data either."
  - text: "`head` does not change, because the insertion is not at the front."
    correct: true
  - text: "The step labeled 1st must happen before the step labeled 2nd."
    correct: true
  - text: "Doing this insert requires a pointer to the node **before** the insertion point."
    correct: true
  - text: "The new node had to be allocated with `malloc`, so the insert includes a heap allocation."
    correct: true
feedback:
  general: "Four things are going on here and it is worth separating them. `head` is untouched because the new node goes into the middle - only a front insertion changes `head`, which is exactly why `add_front` has to return the new head while a mid-list insert does not. The ordering of the two pointer writes is not stylistic: wire the new node up first (`1st`), then redirect the existing node (`2nd`). Reverse them and the only pointer to the rest of the list is overwritten before anything else refers to it, leaking everything downstream. You also need a pointer to the node **before** the insertion point, because a singly linked list has no way to go backwards - and finding that node from the head is the $O(n)$ part of an otherwise $O(1)$ operation. And the `malloc` is a real cost worth naming: linked-list insertion is cheap in *pointer work* but every node is a separate heap allocation, which is far from free. The false statement is the comparison that makes the whole structure worthwhile: inserting into a vector at a middle position **does** move data - every element after the insertion point shifts up one slot, which is $O(n)$ of copying."
---

A node holding 25 is being spliced between the existing nodes:

```dot
digraph ll {
  rankdir=LR;
  node [shape=record, fontname="Helvetica"];
  head [shape=plaintext, label="head"];
  n15 [label="{<d> 15 |<n> next}"];
  n40 [label="{<d> 40 |<n> NULL}"];
  nn  [label="{<d> 25 |<n> next}", style=filled, fillcolor="#ffe9b8"];
  head -> n15:d;
  n15:n -> n40:d [style=dashed, color="#999999", label=" old"];
  n15:n -> nn:d  [color="#c47f00", penwidth=2, label=" 2nd"];
  nn:n  -> n40:d [color="#c47f00", penwidth=2, label=" 1st"];
}
```

Select **every** true statement.
