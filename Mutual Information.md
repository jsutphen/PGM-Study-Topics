# Mutual Information

Information exchanged between two symbols is: 

$$
I(x_i,y_j) = \log \left(
    \frac{P(x_i|y_j)}{P(x_i)} \right)
$$

By averaging over the various symbols in the distributions, we get mutual information:

$$
I(X;Y) = \sum_i \sum_j 
  P(x_i,y_j) \log \left(
    \frac{P(x_i|y_j)}{P(x_i)} \right)
$$

One important result which can be derived from the formulation above is that mutual information measures the average reduction in uncertainty about $X$ that results from learning $Y$:

$$
I(X;Y) = H(X) - H(X|Y)
$$
