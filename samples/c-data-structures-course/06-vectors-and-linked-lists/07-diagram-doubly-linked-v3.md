---
id: m06-diagram-doubly-linked-v3
title: Why a doubly linked list removes from the back cheaply - variation 3
kind: multiple_select
points: 1
tags: [module-06, diagram]
choices:
  - text: "A doubly linked list can remove a node in $O(1)$ **given a pointer to that node**, which a singly linked list cannot."
    correct: true
  - text: "The head node's `prev` is NULL and the tail node's `next` is NULL, marking both ends."
    correct: true
  - text: "This structure supports pushing and popping at **either end** in $O(1)$."
    correct: true
  - text: "A singly linked list can also remove an arbitrary node in $O(1)$ given a pointer to it."
  - text: "Doubly linked lists remove the need to check for an empty list when removing."
feedback:
  general: "Removing a node in $O(1)$ when you already hold a pointer to it is the property that makes doubly linked lists worth their overhead, and the contrast with a singly linked list is exactly why. Given a pointer to some node `x`, removing it means connecting its neighbors to each other - which needs both of them. A doubly linked list has them: `x->prev` and `x->next` are right there, so the removal is four assignments and $O(1)$. A singly linked list has only `x->next`, and nothing anywhere points backwards, so the predecessor can only be found by walking from the head - $O(n)$, no matter that you were handed the node itself. That single asymmetry is why data structures that need arbitrary removal, such as an LRU cache, use doubly linked lists. The NULL terminators at both ends are how you know when to stop in either direction. And because both ends are cheap, all four operations - push and pop at the head, push and pop at the tail - are $O(1)$, which is what the module means by being quick from both sides. Dropping the empty-list check is one thing a doubly linked list does **not** buy you: that case never goes away. Removing from a list with one node still has to set both `head` and `tail` to NULL, and forgetting it leaves a dangling pointer whichever list type you chose."
---

```dot
digraph dll {
  rankdir=LR;
  node [shape=record, fontname="Helvetica"];
  head [shape=plaintext, label="head"];
  tail [shape=plaintext, label="tail"];
  a [label="{<p> NULL |<d> 5 |<n> }"];
  b [label="{<p>  |<d> 15 |<n> }"];
  c [label="{<p>  |<d> 25 |<n> NULL}"];
  head -> a:d;
  tail -> c:d;
  a:n -> b:d [label=" next"];
  b:n -> c:d [label=" next"];
  c:p -> b:d [label=" prev", color="#c47f00"];
  b:p -> a:d [label=" prev", color="#c47f00"];
}
```

Select **every** true statement.
