---
id: m09-theory-growth-comparison-v3
title: What the growth rates mean in practice - variation 3
kind: multiple_select
points: 1
tags: [module-09, theory]
choices:
  - text: "An exponential algorithm can look perfectly fast on the small inputs you test with, and fail completely on real ones."
    correct: true
  - text: "Timings alone cannot distinguish $O(n)$ from $O(n \\log n)$ reliably, which is why counting operations matters."
    correct: true
  - text: "Buying a computer ten times faster makes an exponential algorithm usable at roughly ten times the input size."
  - text: "Iterative Fibonacci is $O(n)$: `fib(30)` performs 29 additions."
    correct: true
  - text: "Plain recursion is $O(n^2)$ - slow, but still polynomial."
feedback:
  general: "An exponential algorithm looking fine on test data is the practical warning this whole module exists to deliver: at $n = 5$ plain recursion costs 7 additions against 4, a difference nobody would notice, and at $n = 50$ it is unreachable. A performance problem invisible on test data and fatal on real data is exactly the kind you have to *reason* about rather than measure once. That is also why counting operations beats timing: two algorithms an $O(\\log n)$ factor apart differ by maybe 20 times at $n = 10^6$, which is easily swamped by cache behavior, compiler flags and whatever else the machine is doing. The hardware statement is the instructive false one. A machine ten times faster buys an exponential algorithm about **five more units** of input, not ten times the input - because $\\varphi^5 \\approx 11$, so five extra steps consume the entire speedup. Hardware improvements move a polynomial algorithm's ceiling multiplicatively and an exponential one's only additively, which is why you cannot buy your way out of exponential growth. And plain recursion is not $O(n^2)$: quadratic is polynomial and perfectly tractable at $n = 50$, whereas recursive `fib(50)` is not something you can wait for."
---

Select **every** true statement about how these approaches to Fibonacci grow.
