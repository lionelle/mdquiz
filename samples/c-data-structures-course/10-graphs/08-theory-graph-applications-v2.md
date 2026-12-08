---
id: m10-theory-graph-applications-v2
title: Modeling problems as graphs - variation 2
kind: multiple_select
points: 1
tags: [module-10, theory]
choices:
  - text: "A linked list is a graph too - each node has at most one outgoing edge."
    correct: true
  - text: "Deciding what a vertex represents and what an edge means is most of the modeling work."
    correct: true
  - text: "A tree traversal needs no `visited` array, because a tree has no cycles."
    correct: true
  - text: "Social networks are usually modeled as directed graphs, since friendship is one-way."
  - text: "A graph must be connected to be a valid graph."
feedback:
  general: "Recognizing the structures you already know as graphs is worth doing, because it makes clear how general the vocabulary is. A linked list is a graph where every vertex has out-degree **at most** 1 - the tail has none, which is what terminates it - and the whole thing is a single path; a tree is a connected acyclic graph; and both are special cases with enough extra structure to permit cheaper algorithms. The tree case is the practical one: because a tree has no cycles, a traversal cannot arrive anywhere twice, which is exactly why the Module 07 traversals needed no `visited` array while the graph traversals here do. And the modeling question really is the hard part - deciding what a vertex is and what an edge means determines everything that follows, including whether direction and weight belong in the model at all. The two false statements: friendship is normally **mutual**, so social networks are usually undirected (a *following* relationship, as on some platforms, would be directed - the distinction is in the relationship, not in the medium). And a graph need not be connected: a disconnected graph is perfectly valid, it simply has more than one component, which is why a full traversal may have to restart from each unvisited vertex."
---

Select **every** true statement.
