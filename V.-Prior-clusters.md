## Running PhyCLIP with prior clustering information 
N.B. **Prior implementation is ONLY supported with the __Gurobi__ ILP solver (see [Installation](http://github.com/alvinxhan/PhyCLIP/wiki/I.-Installation))**

If prior information that certain sequences should be clustered together is known, PhyCLIP allows the user to input such prior information into the ILP model. Based on a hierarchical multi-objective optimisation approach, PhyCLIP will first optimise the primary objective (i.e. cluster as many sequences as possible) before doing so for the secondary objective, that is to cluster as many prior sequences under the same prior cluster as possible, without degrading the solution quality of the primary objective. 

To implement the prior, additionally prepare the following tab-delimited prior input file: 
```
PRIOR-CLUSTER-ID {tab} Sequence name (must be the same as in tree)

e.g. 
1{tab}seq_A
1{tab}seq_B
2{tab}seq_C
2{tab}seq_D
2{tab}seq_E
...
```

Each prior cluster should come with a unique prior cluster ID (It doesn't necessarily need to be integers so long as they are unique). 

If you are using the clustering results from a previous PhyCLIP run, you do **NOT** need to prepare the aformentioned file but just use the output cluster file from that run (**cluster\_{gam\_method}\_{hypo\_test}\_{sol\_index}_{_S_}\_{_FDR_}\_{_gamma_}\_{tree_filename}.txt**, see [III. Output files](http://github.com/alvinxhan/PhyCLIP/wiki/III.-Output-files)) as the prior input file. 

In your Terminal/Command Prompt: 
```
$ phyclip.py --input_file </path/to/input_file.txt> --prior </path/to/prior_input_file.txt>
``` 

By default, equal weights are given to all input prior clusters (e.g. maintaining that the 2 sequences of prior cluster 1 should be clustered together in the output is given the same importance as doing so for prior cluster 2 comprising of 3 sequences). 

If you have justifiable, differential confidence between the input prior clusters, you may also provide weights for the individual prior clusters. To do so, separately prepare the following input: 
```
PRIOR-CLUSTER-ID {tab} Weight (int or float)

e.g. 
1{tab}0.2
2{tab}0.6
...
```

In your Terminal/Command Prompt: 
```
$ phyclip.py --input_file </path/to/input_file.txt> --prior </path/to/prior_input_file.txt> --prior_weights </path/to/prior_weights_input_file.txt>
```

Note that if the weights are given as floats, PhyCLIP expects the summation of weights across all prior clusters to be 1. Otherwise, PhyCLIP will calculate the normalized weights. 

## Important
1. Note that the final output clusters are secondarily optimised to retain as many sequences of the same prior cluster under the same clade but **NOT** the separateness between these prior clusters. Incorporating the latter may bias the statistical distinction between the clusters, which should be based solely on their differential diversity.  

2. If you do choose to run PhyCLIP with a prior, we highly encourage that you perform a separate analysis **without** the prior, compare the results obtained and decide which clustering configuration best answers your research question. 