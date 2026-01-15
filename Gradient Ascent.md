# Gradient Ascent

Gradient ascent updates the parameters of the Bayes network by maximizing the log-likelihood. The gradient of the log-likelihood is:

$$
\frac{\partial l(\theta, D)} {\partial \theta_{k,pa}} 
= \frac {1} {\theta_{k,pa}} 
\sum_j {\log P(k,pa|X_j,\Phi)}
$$

Where $\theta_{k,pa}$ is the parameter of node value $k$ with parent values $pa$, $l(\theta, D)$ is the likelihood of the parameters given the data, $P(k,pa|X_j,\Phi)$ is the probability of the network with the $k,pa,X_j$ values fixed, with the current parametrization.