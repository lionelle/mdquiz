---
id: m08-theory-load-factor-v3
title: Load factor - variation 3
kind: multiple_select
points: 1
tags: [module-08, theory]
choices:
  - text: "A table holding 7 items in 14 buckets has a load factor of 0.5."
    correct: true
  - text: "Removing items lowers the load factor, just as adding them raises it."
    correct: true
  - text: "Resizing changes `num_buckets`, so `hash % num_buckets` has to be recomputed for every existing key."
    correct: true
  - text: "The load factor is fixed when the table is created."
  - text: "Choosing a much larger table up front removes the need for a hash function to spread keys well."
feedback:
  general: "Seven items in fourteen buckets is 0.5 - half full, comfortably within the range where lookups stay fast. The load factor is emphatically **not** fixed at creation: it changes with every insertion and every removal, which is the whole point of monitoring it. This course's table watches it in one direction - grow once it passes about 0.7 - but the ratio itself moves both ways as items come and go. The rehashing statement is the key mechanical fact: the bucket index is `hash % num_buckets`, so the moment the size changes that division has to be redone for **every** key and the table rebuilt entry by entry - a resize is $O(n)$, never a copy. (Most keys land somewhere new; a few may happen to keep the same index, which is why the claim is that every key must be *recomputed*, not that every key must *move*.) Sizing the table generously to avoid needing a good hash is the tempting shortcut, and it is false. An enormous table with a bad hash still piles keys into whichever few buckets that hash favors, leaving the rest empty; you would waste the memory and gain nothing. Distribution and load factor are independent problems, and you need both under control."
---

Select **every** true statement.
