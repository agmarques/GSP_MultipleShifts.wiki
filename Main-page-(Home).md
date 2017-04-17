# NETWORK TOPOLOGY INFERENCE WITH MULTIPLE SHIFTS

**Abstract/Goal:** We investigate the identification of the topology of a collection of undirected weighted graphs from the observation of signals defined on a common set of nodes. To address this problem two main assumptions are considered: (i) the topology of the different networks is related, so that joint identification of them is beneficial; and (ii) the edges in the graph encode direct relationships between the corresponding nodes which render the values of the observed signals correlated. To model the relationship between the observations and the underlying graph it is assumed that the signals are graph-stationary, which is equivalent to saying that the mapping that relates the matrix representing the topology of the graph to the covariance of the observations can be accurately represented as a matrix polynomial. The joint network topology inference problem is formulated as a constrained sparse recovery problem, where the sought graphs are sparse and different metrics to assess the similarity among them are investigated, paying particular attention to setups where the graphs differ only on a few links. Provably-tight convex relaxations are developed, robust designs are designed and connections with the multiple graphical lasso, which is a particular case of our setup, are investigated. Numerical examples are used to illustrate the effectiveness of the proposed framework when applied to the identification of time-varying graphs as well as protein-graphs corresponding to different individuals. 

## Main matter and problem formulation 

![f1]

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\begin{alignat}{2}
\min_{\{\mathbf{S} ^{(k)}\}_{k=1}^K} \
\sum_{\forall ~k}\|\mathbf{S} ^{(k)}\|_0\;+\sum_{\forall~ k\neq k'} \lambda W_{k,k'}d(\mathbf{S} ^{(k)},\mathbf{S} ^{(k')})                                     \nonumber\\ 
\mathrm{\;\;s. \;t. }  \mathbf{\Sigma} ^{(k)}\mathbf{S} ^{(k)} = \mathbf{S} ^{(k)}\mathbf{\Sigma} ^{(k)},  \;\;
\mathbf{S} ^{(k)} \in \ccalS^{(k)}, \;\; \forall \;k. 
\end{alignat} 
