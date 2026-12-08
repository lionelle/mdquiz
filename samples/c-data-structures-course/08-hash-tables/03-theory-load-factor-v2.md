---
id: m08-theory-load-factor-v2
title: Load factor - variation 2
kind: multiple_select
points: 1
tags: [module-08, theory]
choices:
  - text: "A table holding 9 items in 12 buckets has a load factor of 0.75."
    correct: true
  - text: "With chaining, the load factor is also the **average** chain length."
    correct: true
  - text: "A resize is $O(n)$, so it is amortized across the insertions that led to it."
    correct: true
  - text: "Doubling the bucket count halves the load factor, all else being equal."
    correct: true
  - text: "A load factor below 0.75 guarantees that no bucket holds more than one item."
feedback:
  general: "Load factor is items divided by buckets, so 9 over 12 is 0.75. The reason that number is worth tracking is what it measures: with chaining, the load factor *is* the average chain length, so a load factor of 0.75 means the typical lookup compares slightly fewer than one key after hashing - which is what $O(1)$ average looks like in practice. Doubling the buckets halves the ratio, which is exactly why resizing restores performance. And the cost of a resize follows the same amortized argument as a vector doubling: rehashing every key is $O(n)$, but the table must double again before the next one, so spread across all the insertions it works out to $O(1)$ each. The false statement confuses an average with a guarantee. Load factor says nothing about the **distribution** - a table at 0.5 could have every single key in one bucket and everything else empty, which is precisely the failure a bad hash produces. Low load factor is necessary for good performance, not sufficient; you also need the hash to spread keys evenly."
---

Select **every** true statement.
