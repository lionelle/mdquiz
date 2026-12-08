---
id: m10-match-graph-terms-v3
title: Match each modeling problem to its graph type - variation 3
kind: matching
points: 1
tags: [module-10, theory]
pairs:
  - left: "A road network with one-way streets and distances"
    right: "Directed and weighted"
  - left: "Friendships on a social network"
    right: "Undirected and unweighted"
  - left: "Web pages linking to each other"
    right: "Directed and unweighted"
  - left: "Flight routes with ticket prices, all of them return trips"
    right: "Undirected and weighted"
distractors: ["Neither directed nor a graph at all", "Directed, weighted, and necessarily acyclic"]
feedback:
  general: "Modeling is most of the work with graphs, and it comes down to two independent yes/no questions: does an edge have a **direction**, and does it carry a **cost**? The four combinations are all real. A road network has both - one-way streets mean A to B does not imply B to A, and distances are weights. Friendship is the plainest case: mutual, and with nothing to measure on the connection itself. Web links are directed but carry no natural weight, which is exactly the structure PageRank operates on. Return flights with prices are undirected but weighted. The two unused options are worth rejecting explicitly. Everything listed here is genuinely a graph. And 'necessarily acyclic' is a much stronger claim than direction: a directed graph can perfectly well contain a cycle - the road network certainly does - and acyclicity is a separate property you would have to establish rather than assume. Getting these two axes right at the start decides which algorithms are even available to you: BFS gives shortest paths only when the graph is unweighted, and Dijkstra needs the weights to be non-negative."
---

Match each situation to the kind of graph that models it. Not every option is used.
