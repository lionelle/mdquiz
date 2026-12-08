---
id: m06-diagram-doubly-linked-v4
title: Why a doubly linked list removes from the back cheaply - variation 4
kind: multiple_select
points: 1
tags: [module-06, diagram]
choices:
  - text: "The tail pointer alone is enough to remove the last node in $O(1)$ from a **singly** linked list."
  - text: "Walking this list forwards from `head` and backwards from `tail` visits the same three nodes."
    correct: true
  - text: "For every link here, if `x->next` is `y` then `y->prev` is `x`."
    correct: true
  - text: "Removing the last node is $O(1)$ here and $O(n)$ in a singly linked list."
    correct: true
  - text: "Because there are two pointers per node, traversing the whole list is $O(2n)$, which is a different class from $O(n)$."
feedback:
  general: "The mirror-image property - if `x->next` is `y` then `y->prev` is `x` - is the **invariant** a doubly linked list depends on: every link must be reflected by a matching backward link. Maintain it and the two traversals visit the same three nodes; break it at a single node and a forward walk still looks perfect while a backward walk goes astray - a bug that hides until something traverses from the tail, which is exactly what removing the last node does. The tail-pointer shortcut is the important false one, and it is subtle. The problem with removing the tail from a singly linked list is not *finding* it - a tail pointer does that instantly - it is that afterwards the **new** last node must have its `next` set to NULL, and nothing points backwards to tell you which node that is. So you walk from the head: $O(n)$. Here, `tail->prev` answers it in one dereference. Treating $O(2n)$ as a class of its own is a Big-O misunderstanding worth killing off: $O(2n)$ **is** $O(n)$, because constant factors are dropped. Doing twice the work per node changes the constant, not the growth rate, and there is no complexity class between them."
---

```dot
digraph dll {
  rankdir=LR;
  node [shape=record, fontname="Helvetica"];
  head [shape=plaintext, label="head"];
  tail [shape=plaintext, label="tail"];
  a [label="{<p> NULL |<d> 12 |<n> }"];
  b [label="{<p>  |<d> 24 |<n> }"];
  c [label="{<p>  |<d> 36 |<n> NULL}"];
  head -> a:d;
  tail -> c:d;
  a:n -> b:d [label=" next"];
  b:n -> c:d [label=" next"];
  c:p -> b:d [label=" prev", color="#c47f00"];
  b:p -> a:d [label=" prev", color="#c47f00"];
}
```

Select **every** true statement.
