---
id: m08-diagram-chaining-v4
title: Read a chained hash table - variation 4
kind: multiple_select
points: 1
tags: [module-08, diagram]
choices:
  - text: "Six of the eight buckets are empty, so most of the array it reserved holds nothing."
    correct: true
  - text: "This table stores 2 items in 8 buckets, a load factor of 0.25."
    correct: true
  - text: "Every lookup here costs at most one key comparison."
    correct: true
  - text: "With so few items, iterating this table still means scanning all eight buckets."
    correct: true
  - text: "A load factor this low means the hash function must be a good one."
feedback:
  general: "This is the opposite failure from an overloaded table, and it is a real cost even though nothing is slow. Two items in eight buckets is a load factor of 0.25: no chain is longer than one node, so every lookup hashes once and compares at most once - genuinely $O(1)$, about as good as it gets. What you are paying is **memory**: six of the eight bucket slots hold nothing, and that array was allocated whether or not anything landed in it. Iteration is the other hidden cost - to visit every stored key you must walk the whole bucket array, including the empty slots, so iterating a sparsely populated table costs $O(\\text{buckets})$ rather than $O(\\text{items})$. That is why implementations that shrink do so on the same principle as growing, and why a table sized for a million entries but holding ten is a genuinely poor choice. The false statement is the inference to avoid: load factor measures **fullness**, not distribution, and tells you nothing about the hash. With only two keys placed, almost any hash would look fine here - you cannot judge a hash function from a table this empty."
---

```dot
digraph ht {
  rankdir=LR;
  node [shape=record, fontname="Helvetica"];
  buckets [label="{<b0> 0 |<b1> 1 |<b2> 2 |<b3> 3 |<b4> 4 |<b5> 5 |<b6> 6 |<b7> 7}"];
  fig [label="{fig | NULL}"];
  yam [label="{yam | NULL}"];
  buckets:b2 -> fig;
  buckets:b6 -> yam;
}
```

Select **every** true statement.
