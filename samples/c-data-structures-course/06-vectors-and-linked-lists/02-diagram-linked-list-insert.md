---
id: m06-diagram-linked-list-insert
title: Insert a node into a singly linked list
kind: multiple_select
points: 1
tags: [module-06, diagram]
choices:
  - text: "`newNode->next` must be set to the node holding 30 **before** `n10->next` is changed."
    correct: true
  - text: "After the insert, following `head` gives 10, 20, 30."
    correct: true
  - text: "Only one existing pointer had to change: the `next` field of the node holding 10."
    correct: true
  - text: "No existing element had to be moved in memory."
    correct: true
  - text: "The nodes must sit next to each other in memory for this to work."
feedback:
  general: "This is the operation linked lists exist for. Splicing 20 in between 10 and 30 changes exactly **one** existing pointer - the `next` of the node holding 10 - and moves no data at all. A vector would have had to shift every element after the insertion point. The ordering matters: set `newNode->next = n30;` first, then `n10->next = newNode;`. Do it the other way round and you overwrite the only pointer to 30 before anything else refers to it, and the rest of the list is leaked - unreachable and unfreeable. The idea that nodes must sit next to each other is the mental model to discard: they come from separate `malloc` calls and can be anywhere on the heap. The order is defined entirely by the pointers, not by addresses, which is exactly why there is no index arithmetic and no $O(1)$ access."
---

A node holding 20 is being spliced between the existing nodes:

```dot
digraph ll {
  rankdir=LR;
  node [shape=record, fontname="Helvetica"];
  head [shape=plaintext, label="head"];
  n10 [label="{<d> 10 |<n> next}"];
  n30 [label="{<d> 30 |<n> NULL}"];
  nn  [label="{<d> 20 |<n> next}", style=filled, fillcolor="#ffe9b8"];
  head -> n10:d;
  n10:n -> n30:d [style=dashed, color="#999999", label=" old"];
  n10:n -> nn:d  [color="#c47f00", penwidth=2, label=" 2nd"];
  nn:n  -> n30:d [color="#c47f00", penwidth=2, label=" 1st"];
}
```

Select **every** true statement.
