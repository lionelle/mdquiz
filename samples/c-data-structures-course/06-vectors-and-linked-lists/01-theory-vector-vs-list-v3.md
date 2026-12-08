---
id: m06-theory-vector-vs-list-v3
title: Vector compared to linked list - variation 3
kind: multiple_select
points: 1
tags: [module-06, theory]
choices:
  - text: "A linked list wastes no memory on unused capacity, whereas a vector may hold empty slots."
    correct: true
  - text: "Appending to a vector is $O(1)$ amortized, not $O(1)$ in the worst case."
    correct: true
  - text: "A linked list can be binary searched in $O(\\log n)$, since it is just a different way of storing an array."
  - text: "A singly linked list cannot be walked **backwards** - every traversal runs from head towards tail."
    correct: true
  - text: "Doubling a vector's capacity is free, because the operating system just extends the existing block."
feedback:
  general: "The memory comparison cuts both ways, which is worth being precise about. A vector over-allocates: after doubling it may be half empty, and that slack is wasted. A linked list allocates exactly one node per element - but each node carries a pointer (8 bytes here) plus whatever the allocator adds as per-block overhead, which for small elements can easily exceed the vector's slack. Neither is simply 'more efficient'. Appending is the amortized case: usually one write, occasionally an $O(n)$ copy when the array doubles, averaging out to $O(1)$ per append but never guaranteed for any *particular* append - a distinction that matters if you need predictable latency. And the one-directionality is the defining constraint of a singly linked list: `next` is the only link, so you can never step back towards the head, which is the root of every asymmetry in this module. (A tail pointer reaches the *last* node in $O(1)$, but not the one before it - which is exactly why removing from the back is still $O(n)$.) The two false statements: binary search needs $O(1)$ access to the middle element, and a list cannot provide it - you would have to walk to the midpoint, making each step $O(n)$ and destroying the point. And growing a vector means `realloc`, which frequently allocates a **new** block elsewhere and copies every element across; it is $O(n)$ work, not a free extension."
---

Select **every** true statement.
