# Naive Bayes Classifier

The Naive Bayes classifier assigns a class to a sample based on its attributes:

$$
c = \arg \max_c P(c|x_1,...,x_N) \\
= \arg \max_c P(x_1,...,x_N|c) P(c)
$$

The Naive Bayes classifier allows this to be solved efficiently by assuming that:

$$
P(x_1,...,x_N|C) = P(x_1|C) ... P(x_N|C)
$$