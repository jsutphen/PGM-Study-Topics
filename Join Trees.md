# Join Trees

Cliques are complete subgraphs. That is, they are a subgraph in which every possible pair of nodes is connected by a set of edges.

A maximal clique is a clique for which adding any additional edges would result in an incomplete subgraph.

Join trees (also known as junction trees or clique tree) are a representation of graphs. Their nodes are subsets of the graph. If two tree nodes have graph nodes in common, these common graph nodes are also in all intermediate tree nodes.

Triangulated graphs can be transformed into join trees:

While there are nodes left in the graph:
- Select simplical node $X$
- Set i to the number of nodes which only have neighbors in the clique of $X$
- Assign to $V_i$ the set of nodes in the familiy of $X$
- Eliminate the nodes which only have neighbors in the familiy of $X$
- Assign to $S_i$ the remaining nodes in the family

Make a join tree using the obtained subsets as nodes. Connect each $V$ to its $S$ and each $S_i$ to a $V_j$ so that $i<j$ and $S_i$ is a subset of $V_j$.