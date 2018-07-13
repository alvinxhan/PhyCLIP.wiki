## PhyCLIP (_Phylogenetic Clustering by Linear Integer Programming_)

PhyCLIP is an integer linear programming (ILP) approach that optimally delineates a tree into statistically-principled clusters. Other than a **_rooted_** phylogeny, 3 additional inputs are required from the user: 
1. Minimum number of sequences (_S_) that can be quantified as a cluster.
2. Multiple of deviations (_gamma_) from the grand median of the mean pairwise sequence patristic distance that defines the within-cluster divergence limit. 
3. False discovery rate (_FDR_) to infer that the diversity observed for every combinatorial pair of output clusters is significantly distinct from one another.

A manuscript describing PhyCLIP is available here:  
MANUSCRIPT LINK

We highly encourage that you go through this documentation before starting your analysis. However, if you would like to promptly run PhyCLIP using the recommended procedure, go to [Quickstart].(http://github.com/alvinxhan/PhyCLIP/wiki/0.-Quickstart)

Contents:  
I. [Installation](http://github.com/alvinxhan/PhyCLIP/wiki/I.-Installation)  
II. [Usage guide](http://github.com/alvinxhan/PhyCLIP/wiki/II.-Usage-guide)  
III. [Output files](http://github.com/alvinxhan/PhyCLIP/wiki/III.-Output-files)  
IV. [Optimising input parameters](http://github.com/alvinxhan/PhyCLIP/wiki/IV.-Optimising-input-parameters)  
V. [Prior clusters](http://github.com/alvinxhan/PhyCLIP/wiki/V.-Prior-clusters)