# PhyCLIP (_Phylogenetic Clustering by Linear Integer Programming_) v2.1

PhyCLIP is an integer linear programming (ILP) approach that optimally delineates a tree into statistically-principled clusters. Minimally, apart from a **_rooted_** phylogeny, 3 additional inputs are required from the user: 
1. Minimum number of sequences (_S_) that can be quantified as a cluster.
2. Multiple of deviations (_gamma_) from the grand median of the mean pairwise sequence patristic distance that defines the within-cluster divergence limit. 
3. False discovery rate (_FDR_) to infer that the diversity observed for every combinatorial pair of output clusters is significantly distinct from one another.

A manuscript describing PhyCLIP (version 1.0) is published in *Molecular Biology and Evolution*:  
Phylogenetic Clustering by Linear Integer Programming (PhyCLIP)
Alvin Xiaochuan Han, Edyth Parker, Frits Scholer, Sebastian Maurer-Stroh, Colin Russell
*Molecular Biology and Evolution*, msz053; doi: [https://doi.org/10.1093/molbev/msz053](https://doi.org/10.1093/molbev/msz053)

**We highly encourage that you go through this documentation before starting your analysis**.  

However, if you would like to promptly run PhyCLIP using the recommended procedure, you may go to:  

  * [Quickstart for **beginners**](http://github.com/alvinxhan/PhyCLIP/wiki/I.-Quickstart-(Beginners)) - for those who are new or unfamiliar with terminal/command prompt operations. 
  * [Quickstart for **advanced users**](http://github.com/alvinxhan/PhyCLIP/wiki/I.-Quickstart-(Advanced-users))

Contents:  
I-a. [Quickstart for beginners](http://github.com/alvinxhan/PhyCLIP/wiki/I.-Quickstart-(Beginners))  
I-b. [Quickstart for advanced users](http://github.com/alvinxhan/PhyCLIP/wiki/I.-Quickstart-(Advanced-users))  
II. [Installation](http://github.com/alvinxhan/PhyCLIP/wiki/II.-Installation)  
III. [Usage guide](http://github.com/alvinxhan/PhyCLIP/wiki/III.-Usage-guide)  
IV. [Output files](http://github.com/alvinxhan/PhyCLIP/wiki/IV.-Output-files)  
V. [Optimising input parameters](http://github.com/alvinxhan/PhyCLIP/wiki/V.-Optimising-input-parameters)  
VI. [Prior clusters](http://github.com/alvinxhan/PhyCLIP/wiki/VI.-Prior-clusters)  
VII. [Troubleshoot](http://github.com/alvinxhan/PhyCLIP/wiki/VII.-Troubleshoot)