---
id: m06-diagram-linked-list-insert-v4
title: Insert a node into a singly linked list - variation 4
kind: multiple_select
points: 1
tags: [module-06, diagram]
choices:
  - text: "Following `head` after the insert gives 4, 6, 8."
    correct: true
  - text: "Exactly two pointer assignments are needed, and only one of them modifies an existing node."
    correct: true
  - text: "The insert is $O(n)$, because the new node has to be given the correct index."
  - text: "If the list had 1000 more nodes after 8, none of them would need to change."
    correct: true
  - text: "The dashed arrow shows a pointer that still exists after the insert."
feedback:
  general: "Counting the work exactly is the point of this diagram. Two assignments happen: `newNode->next = n8;` and `n4->next = newNode;`. Only the second touches a node that already existed - the first writes into the brand-new node, which nothing else can see yet. That is why the operation is $O(1)$ regardless of list length, and why a thousand nodes downstream would be entirely unaffected: they are reached through the same pointers as before, and nothing about them changed. The two false statements are both worth pinning down. A linked list has **no indices at all** - position is defined purely by the chain of pointers, so there is nothing to assign and nothing to renumber. That is the same property that costs the list its $O(1)$ access, and here it is what makes the insert cheap. And the dashed arrow is the *old* link, drawn only to show what is being replaced: after the insert it is gone, because `n4->next` can hold exactly one value. Reading a before-and-after diagram means being clear about which arrows are still live, and the dashed one is not."
---

A node holding 6 is being spliced between the existing nodes:

```dot
digraph ll {
  rankdir=LR;
  node [shape=record, fontname="Helvetica"];
  head [shape=plaintext, label="head"];
  n4 [label="{<d> 4 |<n> next}"];
  n8 [label="{<d> 8 |<n> NULL}"];
  nn  [label="{<d> 6 |<n> next}", style=filled, fillcolor="#ffe9b8"];
  head -> n4:d;
  n4:n -> n8:d [style=dashed, color="#999999", label=" old"];
  n4:n -> nn:d  [color="#c47f00", penwidth=2, label=" 2nd"];
  nn:n  -> n8:d [color="#c47f00", penwidth=2, label=" 1st"];
}
```

Select **every** true statement.
