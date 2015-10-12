**Overall Goal**

We'll say that a _path_ is an ordered list of nodes and edges connecting two nodes. A _type of path_ is an ordered list of node types and edge types connecting two nodes.

We'll start by trying to reproduce the results from MarcLab's Aii paper: find all types of paths from 'Rod BC's to 'GC.' 

The general form of this problem is: find all types of paths from cells of label X to cells of label Y.


**Individual steps of that problem**

1. We can already find paths between two cell ids (see intermediatePaths.py)
1. Can we turn a path into a type of path?
1. Can we find all cells of a given label? (e.g., all Rod BCs and all GCs)
1. Using the result of #2, can we create sets of all Rod BCs and all GCs?
1. Using the result of #3, can we find paths between all pairs of these cells? We'll limit it to five hops for now.

**Potential issues**

1. How will we handle overlapping paths? e.g., (\<node 0\>, \<edge 1\>, \<node 1\>) and (\<node 0\>, \<edge 2\>, \<node 2\>, \<edge 4\>, \<node 0\>, \<edge 1\>, \<node 1\>)
