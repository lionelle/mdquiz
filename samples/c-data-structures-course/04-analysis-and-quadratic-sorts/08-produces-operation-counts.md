---
id: m04-produces-operation-counts
title: Count the operations
kind: fill_in_blank
points: 1
tags: [module-04, theory]
blanks:
  a:
    answers: ["45"]
    match: exact
  b:
    answers: ["4950"]
    match: exact
  c:
    answers: ["110"]
    match: exact
feedback:
  general: "Selection sort compares $n-1$ elements on the first pass, $n-2$ on the second, and so on down to 1. That sum is $n(n-1)/2$. For $n = 10$ that is $10 \\times 9 / 2 = 45$; for $n = 100$ it is $100 \\times 99 / 2 = 4950$. Now compare the two: the input grew by a factor of 10, and the work grew by a factor of exactly 110 - close to $10^2 = 100$, and approaching it as $n$ rises, since the $-1$ matters less and less. Squaring the input growth is what $O(n^2)$ *means* in practice, and it is the reason quadratic sorts stop being usable well before the data looks large. The $n(n-1)/2$ formula also shows why the $-1$ and the $/2$ get dropped: neither changes how the number grows."
---

Selection sort makes $n-1$ comparisons on its first pass, $n-2$ on the second, and so on, giving $\frac{n(n-1)}{2}$ in total.

For $n = 10$, the number of comparisons is {{a}}

For $n = 100$, the number of comparisons is {{b}}

The input grew 10 times larger. How many times more work is that? Divide the two counts. {{c}}

> Enter every answer as a plain number - no commas, and no `x` or `times`.
