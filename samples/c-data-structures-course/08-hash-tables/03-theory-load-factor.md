---
id: m08-theory-load-factor
title: Load factor
kind: multiple_select
points: 1
tags: [module-08, theory]
choices:
  - text: "Load factor is the number of stored items divided by the number of buckets."
    correct: true
  - text: "A table holding 6 items in 10 buckets has a load factor of 0.6."
    correct: true
  - text: "As the load factor rises, chains get longer and lookups slow down."
    correct: true
  - text: "Resizing the table means every key has to be rehashed, because the bucket index depends on the table size."
    correct: true
  - text: "When the table is resized, each item can simply be copied to the same bucket index in the larger table."
feedback:
  general: "Load factor measures how full the table is, and it is the number that decides when to grow. Six items in ten buckets is 0.6. The reason it matters is that with chaining the *average* chain length is the load factor, so lookup cost rises with it - which is why implementations resize once it passes a threshold, often somewhere around 0.75. Resizing is expensive in a way that is easy to miss: the bucket index is computed as `hash % table_size`, so changing the size changes where every existing key belongs and the whole table must be rebuilt, not copied. The false statement is what makes resizing expensive: items cannot be copied to the same index, because the index is `hash % table_size` and the size just changed. Every key must be **rehashed** into the new table, which is why a resize costs $O(n)$ and why this course triggers it at a load factor around 0.7 rather than waiting."
---

Select **every** true statement.
