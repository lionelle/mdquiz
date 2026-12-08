---
id: m04-produces-operation-counts-v3
title: Count the operations - variation 3
kind: fill_in_blank
points: 1
tags: [module-04, theory]
blanks:
  a:
    answers: ["55"]
    match: exact
  b:
    answers: ["5995"]
    match: exact
  c:
    answers: ["109"]
    match: exact
feedback:
  general: "In its worst case - reverse-sorted input - bubble sort compares every remaining pair on every pass: $n-1$ comparisons on the first, $n-2$ on the second, down to 1. That sum is $n(n-1)/2$, the same formula selection sort follows. For $n = 11$ that is $11 \\times 10 / 2 = 55$; for $n = 110$ it is $110 \\times 109 / 2 = 5995$. The input grew by a factor of 10 and the work grew by a factor of exactly 109 - close to $10^2 = 100$, and closing on it as $n$ rises, because the $-1$ in the formula matters less and less. That is what $O(n^2)$ means in practice: squaring the input growth. It is also worth noticing that bubble and selection sort share this exact comparison count, so Big-O cannot distinguish them and neither can the raw number - what separates them is the number of **swaps**, and whether an early exit is possible at all."
---

In the worst case, bubble sort makes $n-1$ comparisons on its first pass, $n-2$ on the second, and so on, giving $\frac{n(n-1)}{2}$ in total.

For $n = 11$, the number of comparisons is {{a}}

For $n = 110$, the number of comparisons is {{b}}

The input grew 10 times larger. How many times more work is that? Divide the two counts. {{c}}

> Enter every answer as a plain number - no commas, and no `x` or `times`.
