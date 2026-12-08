---
id: m06-diagram-linked-list-insert-v2
title: Insert a node into a singly linked list - variation 2
kind: multiple_select
points: 1
tags: [module-06, diagram]
choices:
  - text: "The nodes must sit next to each other in memory for this to work."
  - text: "Doing the two assignments in the opposite order - so `n50->next` is read after it has been overwritten - would leak the node holding 90."
    correct: true
  - text: "After the insert, following `head` gives 50, 70, 90."
    correct: true
  - text: "The node holding 90 is not modified at all by this operation."
    correct: true
  - text: "Inserting here costs $O(n)$, because the list has to be renumbered afterwards."
feedback:
  general: "This is the operation linked lists exist for. Splicing 70 in between 50 and 90 changes exactly **one** existing pointer - the `next` of the node holding 50 - and moves no data whatsoever. The node holding 90 is untouched: something new now points at it, but nothing inside it changes, which is precisely why a vector's shifting is unnecessary here. The ordering is the part to get right, and the diagram labels it: set `newNode->next = n90;` first, then `n50->next = newNode;`. Do it the other way round and you overwrite the only pointer to 90 before anything else refers to it - the node holding 90 becomes unreachable and unfreeable, a leak. The two false statements: nodes come from separate `malloc` calls and can be anywhere on the heap, since the order is defined entirely by the pointers rather than by addresses. And there is no renumbering to do - a list has no indices at all, which is the same property that costs it $O(1)$ access."
---

A node holding 70 is being spliced between the existing nodes:

```dot
digraph ll {
  rankdir=LR;
  node [shape=record, fontname="Helvetica"];
  head [shape=plaintext, label="head"];
  n50 [label="{<d> 50 |<n> next}"];
  n90 [label="{<d> 90 |<n> NULL}"];
  nn  [label="{<d> 70 |<n> next}", style=filled, fillcolor="#ffe9b8"];
  head -> n50:d;
  n50:n -> n90:d [style=dashed, color="#999999", label=" old"];
  n50:n -> nn:d  [color="#c47f00", penwidth=2, label=" 2nd"];
  nn:n  -> n90:d [color="#c47f00", penwidth=2, label=" 1st"];
}
```

Select **every** true statement.
