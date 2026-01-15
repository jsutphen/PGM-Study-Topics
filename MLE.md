# MLE

The Likelihood of the parameters given a sample is defined as the probability density function at the sample $x_i$, parametrized with $\theta$.

$$
L(\theta|x_i) = f_X(x_i;\theta)
$$

Maximum Likelihood Estimation maximizes the likelihood of the distribution parameters given data. For this, the individual samples are assumed to be i.i.d. 

Then, the likelihood of all samples $x$ is:

$$
L(\theta|x) = \prod_i f_X(x_i;\theta)
$$

This can be simplified to:

$$
\log L(\theta|x) = \sum_i \log f_X(x_i;\theta)
$$