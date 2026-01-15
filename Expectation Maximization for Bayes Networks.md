# Expectation Maximization for Bayes Networks

If properties are missing in the data points, the expected counts have to be initialized somehow first. Then, these counts can be used to obtain parameters, which can again be used to update the expected counts. 

In complete case analysis, the incomplete rows are discarded and all probabilities are calculated based on the complete rows. Then, all probabilities can simply be counted. 

For expectation, expected counts are calculated for each combination of features. This is the number of complete rows with this feature combination plus rows which can be completed to this combination, scaled by the probability of this combination occurring. 

For example, if there is a row

$$\begin{gathered}
A & B & C \\
\hline
? & F & F
\end{gathered}$$

It is counted to the expected count of FFF with scaling $p(\neg A \vert B, C)$.