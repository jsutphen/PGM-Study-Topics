# Markov Random Field

- A Markov random field is an undirected graphical model which obeys the Markov property: Any two nodes in the graph are independent given a separating subset, where any path between the nodes must flow through the separating subset. 

To convert a Bayes net into a Markov random field, the Bayes net is moralized. Thereby, conditional independence between parents of a shared child is lost. 