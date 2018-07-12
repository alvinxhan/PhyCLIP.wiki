## Why the need to optimise input parameters? 

PhyCLIP’s user-defined parameters (_S_, _gamma_, _FDR_) can be calibrated across a range of input values, optimising the statistical properties of the clustering results to select an optimal parameter set and its associated clustering result. 

**Parameter optimisation criteria should be prioritised by the research question**, as the clustering resolution and cluster definition are dependent on the question, and therefore the degree of information required to capture variant ecological, epidemiological and/or evolutionary processes of interest. 

## How to determine the optimal input parameter set? 
For every clustering result of an input parameter set, PhyCLIP calculates the:  
1. Grand mean of the pairwise patristic distance distribution and its standard deviation
2. Mean of the inter-cluster distance (to all other clusters) and its standard deviation
3. Percentage of sequences clustered
4. Total number of clusters/Mean cluster size 

Each of the above statistic can be used to respectively optimised for the following: 
1. Clustering configuration with the lowest average internal divergence 
2. Clustering configuration with well-separated clusters 
3. Minimise number of unclustered sequences 
4. Tolerable level of stratification of the tree. 

## Recommended procedure 
We reccomend running PhyCLIP using a combination of various input parameter range.  

For example, if you choose to test _S_ = 3-10 (increasing by 1), _FDR_ = 0.05-0.20 (increasing by 0.05) and _gamma_ = 1-3 (increasing by 0.5), generate the following input text file:  
```
/path/to/input_newick_tree.nwk
3-10(1),0.05-0.20(0.05),1-3(0.5)
```

Next, type the following command in your Terminal/Command Prompt. 

For high-resolution clustering (i.e. phylogenetic tree delineated into a large number of small, high confidence clusters with low average internal divergence, tolerating a higher number of unclustered sequences): 
```
$ phyclip.py --input_file </path/to/input_file.txt> --optimise high
```

For a more intermediate resolution (i.e. broadly defined clusters that are still well-separated but encompasses the majority of data in the tree): 
```
$ phyclip.py --input_file </path/to/input_file.txt> --optimise intermediate
```

