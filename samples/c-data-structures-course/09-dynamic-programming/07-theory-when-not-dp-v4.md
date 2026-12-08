---
id: m09-theory-when-not-dp-v4
title: When dynamic programming does not help - variation 4
kind: multiple_select
points: 1
tags: [module-09, theory]
choices:
  - text: "Merge sort's two halves share no subproblems, so it is divide and conquer rather than dynamic programming."
    correct: true
  - text: "Divide and conquer splits into **independent** subproblems; dynamic programming into **overlapping** ones."
    correct: true
  - text: "A DP table can use more memory than the problem is worth, which is a real reason to prefer plain recursion sometimes."
    correct: true
  - text: "Every divide-and-conquer algorithm is also a dynamic programming algorithm."
  - text: "Memoization uses less memory than plain recursion, because it avoids building a large call tree."
feedback:
  general: "The distinction between **independent** and **overlapping** subproblems is the one to be able to state cleanly, because it decides whether DP is even the right tool. Divide and conquer breaks a problem into pieces that do not touch each other - merge sort's two halves, binary search's single remaining range - so nothing is ever computed twice and there is nothing for a cache to catch. Dynamic programming is for the other case, where the pieces keep reappearing. That is why divide and conquer is not a special case of DP: the two techniques are different, and most divide-and-conquer algorithms are emphatically not DP. The memory point is worth taking seriously rather than treating DP as automatically better - a table indexed by two large dimensions can be enormous, and there are problems where the recursion is fast enough and the table would not fit. Claiming memoization uses *less* memory than plain recursion inverts the space comparison, and the reasoning behind it is the trap: the call tree is not stored anywhere. Plain recursion holds only one root-to-leaf path at a time, so it uses $O(n)$; memoization adds a cache **on top of** that same stack, so it uses strictly more."
---

Select **every** true statement.
