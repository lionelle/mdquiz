---
id: m08-theory-load-factor-v4
title: Load factor - variation 4
kind: multiple_select
points: 1
tags: [module-08, theory]
choices:
  - text: "A load factor of 2.0 means a table has twice as many items as buckets."
    correct: true
  - text: "A table holding 3 items in 12 buckets has a load factor of 0.25, so at least three quarters of its buckets are empty."
    correct: true
  - text: "Resizing has to rehash every key, because the bucket index depends on the table size."
    correct: true
  - text: "Growing the table makes individual lookups slower, because there is more memory to search."
feedback:
  general: "Load factor is items over buckets, so 2.0 means twice as many items as buckets - perfectly legal with chaining, where it simply means the average chain is two nodes long and every lookup is doing extra comparisons. Three items in twelve buckets is 0.25, the opposite problem: lookups are as fast as they can be, but at least three quarters of the array is empty and that memory is doing nothing. (At least - three items occupy at most three buckets, and fewer if any of them collide.) That is the trade the load factor threshold balances, and it is why implementations pick something in the region of 0.7 rather than trying to keep the table nearly empty. Rehashing on resize is forced by the arithmetic: `index = hash % num_buckets`, so changing the bucket count relocates every key. The false statement inverts the relationship. A **bigger** table makes lookups **faster**, not slower, because the same keys spread across more buckets means shorter chains. You never search the empty buckets - hashing takes you straight to one - so the size of the array costs memory rather than time. That is the whole reason growing is the fix when a table gets slow."
---

Select **every** true statement.
