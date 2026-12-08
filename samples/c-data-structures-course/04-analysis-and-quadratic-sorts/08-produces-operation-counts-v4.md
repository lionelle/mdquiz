---
id: m04-produces-operation-counts-v4
title: Count the operations - variation 4
kind: fill_in_blank
points: 1
tags: [module-04, theory]
blanks:
  a:
    answers: ["120"]
    match: exact
  b:
    answers: ["12720"]
    match: exact
  c:
    answers: ["106"]
    match: exact
feedback:
  general: "In its worst case - reverse-sorted input - insertion sort has to shift each element past every element before it: 1 comparison to place the second element, 2 for the third, and so on up to $n-1$ for the last. That sum is $n(n-1)/2$, the same formula the other two quadratic sorts follow. For $n = 16$ that is $16 \\times 15 / 2 = 120$; for $n = 160$ it is $160 \\times 159 / 2 = 12720$. The input grew by a factor of 10 and the work grew by a factor of exactly 106 - close to $10^2 = 100$, and closing on it as $n$ rises, since the $-1$ matters less and less. Squaring the input growth is what $O(n^2)$ means in practice. The contrast with insertion sort's **best** case is the thing to carry away: on already-sorted input it does just $n-1$ comparisons, which for $n = 160$ is 159 rather than 12,720 - a difference of roughly 80 times, from exactly the same code on the same size of input. Big-O's worst case is a guarantee, not a prediction of what you will actually see."
---

In the worst case, insertion sort makes 1 comparison to place the second element, 2 to place the third, and so on up to $n-1$, giving $\frac{n(n-1)}{2}$ in total.

For $n = 16$, the number of comparisons is {{a}}

For $n = 160$, the number of comparisons is {{b}}

The input grew 10 times larger. How many times more work is that? Divide the two counts. {{c}}

> Enter every answer as a plain number - no commas, and no `x` or `times`.
