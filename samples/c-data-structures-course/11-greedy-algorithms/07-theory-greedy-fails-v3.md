---
id: m11-theory-greedy-fails-v3
title: When greedy gives the wrong answer - variation 3
kind: multiple_select
points: 1
tags: [module-11, theory]
choices:
  - text: "One counter-example is enough to disprove a greedy rule; no number of passing tests establishes it."
    correct: true
  - text: "Dijkstra is greedy, and it *is* optimal - on graphs with non-negative weights."
    correct: true
  - text: "The non-negative-weights condition is part of Dijkstra's proof, not an incidental detail."
    correct: true
  - text: "Because Dijkstra is provably correct, any greedy graph algorithm is provably correct."
  - text: "Greedy algorithms are only worth using when they are provably optimal."
feedback:
  general: "The asymmetry between disproving and proving is the practical core of this module. Finding one input where a greedy rule loses settles the matter permanently; passing a thousand tests settles nothing, because the failing inputs are often rare - the 21-coin case works for most amounts, which is exactly why nobody notices. Dijkstra is the module's example of greedy done right, and the non-negative-weights condition is load-bearing: the proof works by arguing that no shorter route to the closest unfinalized vertex can exist, since any alternative would pass through a vertex already further away, and with a negative edge that reasoning fails immediately. Drop the hypothesis and the theorem goes with it. The two false statements are both over-reaches in the same direction. Dijkstra's correctness is about Dijkstra, and says nothing about other greedy graph algorithms - each needs its own proof. And greedy is genuinely useful without optimality: on problems where the exact answer would take exponential time, a fast greedy approximation is often the right engineering choice, provided you know that is what you have."
---

Select **every** true statement.
