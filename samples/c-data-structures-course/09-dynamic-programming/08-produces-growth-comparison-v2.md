---
id: m09-theory-growth-comparison-v2
title: What the growth rates mean in practice - variation 2
kind: multiple_select
points: 1
tags: [module-09, theory]
choices:
  - text: "Doubling $n$ doubles the work for the iterative version, and also roughly doubles it for plain recursion."
  - text: "Going from `fib(30)` to `fib(31)` adds one addition to the iterative version and roughly 830,000 to the recursive one."
    correct: true
  - text: "$O(2^n)$ is a valid upper bound for plain recursive Fibonacci, but a loose one."
    correct: true
  - text: "The true growth base is $\\varphi \\approx 1.618$, because the tree is unbalanced."
    correct: true
  - text: "Memoization and tabulation both bring the time back to $O(n)$."
    correct: true
feedback:
  general: "The concrete comparison is the one worth carrying. `fib(30)` costs 1,346,268 additions recursively and 29 iteratively; `fib(31)` costs 2,178,308 and 30. So one extra unit of input adds **one** addition to the loop and exactly 832,040 to the recursion - which is itself `fib(30)` - and the following step will add more still, because the increments themselves are growing. That is the practical meaning of multiplicative growth, and it is why exponential algorithms fail suddenly rather than gradually. The bound $O(2^n)$ is genuinely valid, since $\\varphi^n < 2^n$, but it overstates the tree: the $n-2$ branch bottoms out a level sooner than the $n-1$ branch, so the tree is not full and the true base is the golden ratio. The false statement is the one that treats both versions alike. Doubling $n$ does double the iterative work - $n-1$ becomes $2n-1$ - but for plain recursion it **squares** it. Since the cost grows like $\\varphi^n$, doubling the exponent gives $\\varphi^{2n} = (\\varphi^n)^2$, so the 1,346,268 additions at $n = 30$ become roughly $1.8 \\times 10^{12}$ at $n = 60$. Doubling and squaring are entirely different operations, and the distance between them is why an exponential algorithm fails abruptly rather than gradually."
---

Select **every** true statement about how these approaches to Fibonacci grow.
