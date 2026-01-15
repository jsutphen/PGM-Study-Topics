# Variable Elimination

Variable elimination is an inference algorithm. To obtain a marginal distribution, all variables which are not part of the distribution need to be eliminated. 

- Choose an elimination order
- List all terms $T$ of the network
- For all variables $v$ to be eliminated:
	- select all terms $t \in T$ where $v$ occurs
	- marginalize these terms with $v$ 
	- assign the result to a new function $f$, parametrized with all variables which occur in $t \setminus v$
	- set $T := T \setminus t \cup f$.