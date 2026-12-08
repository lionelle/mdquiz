---
id: m06-theory-vector-vs-list-v4
title: Vector compared to linked list - variation 4
kind: multiple_select
points: 1
tags: [module-06, theory]
choices:
  - text: "Reaching the element at index 500 in a linked list costs 500 pointer hops."
    correct: true
  - text: "A vector computes the address of element $i$ with arithmetic, which is why access is $O(1)$."
    correct: true
  - text: "A linked list's nodes are usually scattered around the heap rather than adjacent."
    correct: true
  - text: "Because a linked list has no fixed capacity, appending to one is always cheaper than appending to a vector."
  - text: "Both structures let you sort with the same algorithm and get the same complexity."
feedback:
  general: "Pointer hops, address arithmetic and scattered nodes are the same underlying fact from three angles. A vector is one contiguous block, so the address of element $i$ is `base + i * sizeof(element)` - one multiply and one add, independent of $i$ and of the array's length, hence $O(1)$. A linked list has no such arithmetic available because its nodes come from separate `malloc` calls and can be anywhere; order is defined by the pointers, not by addresses, so reaching index 500 means following 500 pointers. The two false statements are both over-generalizations. Appending to a list is $O(1)$ with a tail pointer, but it is not *always* cheaper: it costs a `malloc`, which is far more expensive than writing into a slot the vector already owns, so appending a million integers to a vector generally beats appending them to a list despite the occasional doubling. And sorting is emphatically not interchangeable - quick sort depends on indexed access and partitioning in place, so it is a poor fit for a list, while merge sort adapts to lists beautifully and can even do it without the extra array, since merging two lists only relinks nodes. The structure changes which algorithms are available, not just how fast they run."
---

Select **every** true statement.
