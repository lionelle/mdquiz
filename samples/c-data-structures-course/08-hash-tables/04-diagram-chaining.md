---
id: m08-diagram-chaining
title: Read a chained hash table
kind: multiple_select
points: 1
tags: [module-08, diagram]
choices:
  - text: "Looking up `act` hashes to bucket 2, then walks the chain comparing keys."
    correct: true
  - text: "Two keys sharing a bucket does **not** mean they are equal - the chain still compares full keys."
    correct: true
  - text: "Buckets 0, 1 and 3 are empty, so lookups landing there fail immediately."
    correct: true
  - text: "This table stores 3 items in 5 buckets, a load factor of 0.6."
    correct: true
  - text: "Because `cat` and `act` collide, one of them was rejected."
feedback:
  general: "The bucket array is the fast part - hashing gives an index directly - and the chain is the fallback for keys that share it. Landing in bucket 2 does not mean you have found `act`; it means you have found the small set of keys that *might* be `act`, so the lookup then compares full keys down the chain. That distinction is why a hash table needs both a hash function and an equality test, and why a collision costs time but never correctness: **nothing is rejected or overwritten**, the chain simply grows. An empty bucket is the best possible outcome for a failed lookup, since it fails in one step. Counting: three keys across five buckets is a load factor of 0.6, and the two-node chain in bucket 2 is what pushes the average lookup above one comparison."
---

```dot
digraph ht {
  rankdir=LR;
  node [shape=record, fontname="Helvetica"];
  buckets [label="{<b0> 0 |<b1> 1 |<b2> 2 |<b3> 3 |<b4> 4}"];
  cat [label="{cat |<n> }"];
  act [label="{act | NULL}"];
  dog [label="{dog | NULL}"];
  buckets:b2 -> cat;
  cat:n -> act;
  buckets:b4 -> dog;
}
```

Select **every** true statement.
