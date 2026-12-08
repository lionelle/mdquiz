---
id: m06-diagram-doubly-linked-v2
title: Why a doubly linked list removes from the back cheaply - variation 2
kind: multiple_select
points: 1
tags: [module-06, diagram]
choices:
  - text: "Because every node has a `prev`, this list can be traversed backwards from the tail."
    correct: true
  - text: "Removing the node holding 40 requires updating both `tail` and the `next` of the node holding 30."
    correct: true
  - text: "Inserting a node between 20 and 30 here touches **four** pointers, not two."
    correct: true
  - text: "A doubly linked list gives $O(1)$ access to an element **by index**, the way a vector does."
  - text: "The `prev` pointers make the list use the same memory per node as a singly linked list."
feedback:
  general: "The backwards traversal is the whole reason for the extra pointer, and everything else follows from it. Removing the last node needs two updates: `tail` must move to the node holding 30, and that node's `next` must become NULL - and the `prev` pointer is what lets you find it in a single step instead of walking from the head. Insertion costs correspondingly more: splicing a node between 20 and 30 means setting the new node's `next` and `prev`, plus 20's `next` and 30's `prev` - **four** assignments, and every one of them has to be right or the list becomes consistent in one direction only. The two false statements are the honest costs. There is still no index arithmetic: reaching an arbitrary index means following that many pointers, so access is $O(n)$ exactly as in a singly linked list - the `prev` pointer buys you *direction*, not *random access*. (Head and tail are the exceptions, reachable in one step because a pointer is kept to each - but that is two special cases, not indexing.) And each node genuinely does carry an extra pointer, 8 more bytes here, so a doubly linked list of small elements can spend more memory on bookkeeping than on data."
---

```dot
digraph dll {
  rankdir=LR;
  node [shape=record, fontname="Helvetica"];
  head [shape=plaintext, label="head"];
  tail [shape=plaintext, label="tail"];
  a [label="{<p> NULL |<d> 20 |<n> }"];
  b [label="{<p>  |<d> 30 |<n> }"];
  c [label="{<p>  |<d> 40 |<n> NULL}"];
  head -> a:d;
  tail -> c:d;
  a:n -> b:d [label=" next"];
  b:n -> c:d [label=" next"];
  c:p -> b:d [label=" prev", color="#c47f00"];
  b:p -> a:d [label=" prev", color="#c47f00"];
}
```

Select **every** true statement.
