# Loopy Belief Propagation

Belief propagation is originally defined on graphs of variables and factors. Bayes nets can be converted to such structures. If the graph is a tree, inference is exact and requires two runs. If it contains cycles, often enough it still works when convergence is ensured. 

Variable belief: multiply all incoming probabilities

Factor belief: multiply all incoming messages with the internal state

Variable message: multiply all incoming probabilities except the one in which direction a message will be passed

Factor message: multiply all incoming messages with the internal state separately except the one in which direction a message will be passed and sum the results