---
id: m04-produces-operation-counts-v2
title: Count the operations - variation 2
kind: fill_in_blank
points: 1
tags: [module-04, theory]
blanks:
  a:
    answers: ["15"]
    match: exact
  b:
    answers: ["1770"]
    match: exact
  c:
    answers: ["118"]
    match: exact
feedback:
  general: "Selection sort compares $n-1$ elements on the first pass, $n-2$ on the second, and so on down to 1. That sum is $n(n-1)/2$. For $n = 6$ that is $6 \\times 5 / 2 = 15$; for $n = 60$ it is $60 \\times 59 / 2 = 1770$. Now compare the two: the input grew by a factor of 10, and the work grew by a factor of exactly 118 - already in the neighborhood of $10^2 = 100$, and it closes on 100 as $n$ rises, because the $-1$ in the formula matters less and less. Squaring the input growth is what $O(n^2)$ *means* in practice, and it is the reason quadratic sorts stop being usable well before the data looks large. The $n(n-1)/2$ formula also shows why the $-1$ and the $/2$ get dropped: neither changes how the number grows, only what it is at any particular $n$."
---

Selection sort makes $n-1$ comparisons on its first pass, $n-2$ on the second, and so on, giving $\frac{n(n-1)}{2}$ in total.

For $n = 6$, the number of comparisons is {{a}}

For $n = 60$, the number of comparisons is {{b}}

The input grew 10 times larger. How many times more work is that? Divide the two counts. {{c}}

> Enter every answer as a plain number - no commas, and no `x` or `times`.
