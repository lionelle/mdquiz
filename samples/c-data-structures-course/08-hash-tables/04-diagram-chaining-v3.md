---
id: m08-diagram-chaining-v3
title: Read a chained hash table - variation 3
kind: multiple_select
points: 1
tags: [module-08, diagram]
choices:
  - text: "A load factor above 1 means the table has overflowed and inserts will start failing."
  - text: "This table stores 5 items in 4 buckets, a load factor of 1.25."
    correct: true
  - text: "A load factor above 1 is legal with chaining, because a bucket can hold any number of keys."
    correct: true
  - text: "Looking up `pen` costs three key comparisons once it reaches bucket 2."
    correct: true
  - text: "This table is overdue a resize: most implementations grow well before the load factor reaches 1."
    correct: true
feedback:
  general: "This table is deliberately overloaded, and the point is that nothing is *broken* - it is only slow. Five items in four buckets is a load factor of 1.25, which is perfectly legal with chaining because each bucket holds a list of unbounded length. Inserts keep succeeding; the chains just get longer, which is why the false statement is wrong. (Open addressing would be a different story: it stores at most one item per slot, so a load factor of 1 means genuinely full and an insert would have nowhere to go.) The cost shows up in the lookup. Reaching `pen` at the end of bucket 2's three-node chain means comparing `map`, then `net`, then `pen` - three comparisons, against the one you would expect from an $O(1)$ structure. That is what an average chain length of 1.25 buys you, and it is why implementations resize at a threshold around 0.7 rather than waiting for 1: they grow *before* the chains get long, not after. Doubling the buckets here would roughly halve the average chain and restore the constant-time behavior."
---

```dot
digraph ht {
  rankdir=LR;
  node [shape=record, fontname="Helvetica"];
  buckets [label="{<b0> 0 |<b1> 1 |<b2> 2 |<b3> 3}"];
  map [label="{map |<n> }"];
  net [label="{net |<n> }"];
  pen [label="{pen | NULL}"];
  jar [label="{jar | NULL}"];
  urn [label="{urn | NULL}"];
  buckets:b0 -> jar;
  buckets:b2 -> map;
  map:n -> net;
  net:n -> pen;
  buckets:b3 -> urn;
}
```

Select **every** true statement.
