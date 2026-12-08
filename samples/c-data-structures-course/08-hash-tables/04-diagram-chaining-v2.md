---
id: m08-diagram-chaining-v2
title: Read a chained hash table - variation 2
kind: multiple_select
points: 1
tags: [module-08, diagram]
choices:
  - text: "Because `owl` and `ram` share bucket 1, they must be equal keys."
  - text: "This table stores 4 items in 6 buckets, a load factor of about 0.67."
    correct: true
  - text: "Looking up `ram` hashes to bucket 1, then compares `owl` before finding it."
    correct: true
  - text: "A lookup for a key hashing to bucket 0 fails immediately, with no key comparison."
    correct: true
  - text: "The two keys in bucket 1 could be reordered without breaking the table."
    correct: true
feedback:
  general: "The bucket array is the fast part - hashing gives an index directly - and the chain is the fallback for keys that share one. Landing in bucket 1 does not mean you have found `ram`; it means you have found the small set of keys that *might* be `ram`, so the lookup compares full keys down the chain and passes over `owl` first. That is why sharing a bucket says nothing about the keys being equal, and why a hash table needs an equality test as well as a hash function. An empty bucket is the best possible outcome for a failed lookup: nothing to walk, so it fails in one step. Chain order genuinely does not matter for correctness - a chain is an unordered set of colliding keys, and implementations usually insert at the head simply because it is $O(1)$; the only effect of the order is which key gets compared first. Counting: four keys across six buckets is a load factor of 4/6, about 0.67, and the one two-node chain is what pushes the average lookup above a single comparison."
---

```dot
digraph ht {
  rankdir=LR;
  node [shape=record, fontname="Helvetica"];
  buckets [label="{<b0> 0 |<b1> 1 |<b2> 2 |<b3> 3 |<b4> 4 |<b5> 5}"];
  owl [label="{owl |<n> }"];
  ram [label="{ram | NULL}"];
  bat [label="{bat | NULL}"];
  cow [label="{cow | NULL}"];
  buckets:b1 -> owl;
  owl:n -> ram;
  buckets:b3 -> bat;
  buckets:b5 -> cow;
}
```

Select **every** true statement.
