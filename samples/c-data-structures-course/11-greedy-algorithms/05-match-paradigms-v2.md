---
id: m11-match-paradigms-v2
title: Match each algorithm to its paradigm - variation 2
kind: matching
points: 1
tags: [module-11, theory]
pairs:
  - left: "Dijkstra's shortest paths"
    right: "Greedy - finalize the closest unvisited vertex and never revise it"
  - left: "Merge sort"
    right: "Divide and conquer - two independent halves, then combine"
  - left: "Memoized Fibonacci"
    right: "Dynamic programming - overlapping subproblems solved once and stored"
  - left: "Activity selection by earliest finish time"
    right: "Greedy - commit to each compatible activity as it comes"
distractors: ["Exhaustive search - try every possibility and keep the best", "Hashing - reduce the key to an index and look it up"]
feedback:
  general: "Two of these are greedy, which is deliberate: the paradigm is defined by the *shape* of the decision-making, not by the problem area, so a graph algorithm and a scheduling algorithm can share it. Both commit to a locally best choice - the closest vertex, the earliest-finishing activity - and neither ever reconsiders. Merge sort splits into halves that share nothing, so there is no overlap and nothing worth caching: divide and conquer. Memoized Fibonacci is the opposite case, where the same subproblems appear over and over and storing them is the entire optimization. The distinction between overlap and independence is the one that matters most in practice, because it decides whether a cache will help at all: overlap means DP, independence means divide and conquer, and applying the wrong one either wastes memory or leaves an exponential algorithm exponential. The two unused options are real techniques but not paradigms in this sense - exhaustive search is the fallback when no structure is available, and hashing is a data-structure technique rather than a way of decomposing a problem."
---

Match each algorithm to the paradigm it uses. Not every description is used.
