---
id: m06-diagram-doubly-linked
title: Why a doubly linked list removes from the back cheaply
kind: multiple_select
points: 1
tags: [module-06, diagram]
choices:
  - text: "Removing the last node needs the node before it, so its `next` can be set to NULL."
    correct: true
  - text: "In this list, that predecessor is reached in one step through the last node's `prev` pointer."
    correct: true
  - text: "A singly linked list would have to walk from the head to find the same node, making it $O(n)$."
    correct: true
  - text: "Each node here costs an extra pointer compared with a singly linked list."
    correct: true
  - text: "The tail pointer alone is enough to remove the last node in $O(1)$ from a singly linked list."
feedback:
  general: "Removing from the back is the operation that separates the two list types, and the reason is subtle: the problem is not *finding* the last node - a tail pointer does that instantly in either case - it is that after removing it, the **new** last node must have its `next` set to NULL, and that means you need the node before the tail. In a singly linked list nothing points backwards, so the only way to find it is to walk from the head, which is $O(n)$; the tail pointer does not help at all, so it is not enough on its own. A doubly linked list stores a `prev` in every node, so the predecessor is one dereference away and the removal is $O(1)$. The cost is honest and visible in the diagram: every node carries an extra pointer, so the structure uses more memory and every insertion has more pointers to keep consistent."
---

```dot
digraph dll {
  rankdir=LR;
  node [shape=record, fontname="Helvetica"];
  head [shape=plaintext, label="head"];
  tail [shape=plaintext, label="tail"];
  a [label="{<p> NULL |<d> 10 |<n> }"];
  b [label="{<p>  |<d> 20 |<n> }"];
  c [label="{<p>  |<d> 30 |<n> NULL}"];
  head -> a:d;
  tail -> c:d;
  a:n -> b:d [label=" next"];
  b:n -> c:d [label=" next"];
  c:p -> b:d [label=" prev", color="#c47f00"];
  b:p -> a:d [label=" prev", color="#c47f00"];
}
```

Select **every** true statement.
