# Identifying Structure

Identifying the skeleton:

For all combinations $x,y$ of nodes: 
- If there exists a subset of all nodes without $x,y$ for which $x,y$ are independent given the subset, go to next combination
- Else add an edge between $x,y$.

Identifying immoralities:

If the parents are never independent of each other given the child, they are an immorality. 