# D-Separation

D-Separation is a method for finding conditional independencies in a Bayes net. Two nodes are independent if there exists no unblocked path between them. A path is a sequence of edges and is blocked if:

- two edges in the path point to the same node, and neither the node nor one of its descendants are known,
- two edges are incoming and outgoing of a node and the node is known,
- two edges are outgoing of a node and the node is known.

