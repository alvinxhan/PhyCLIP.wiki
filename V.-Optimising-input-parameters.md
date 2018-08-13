## Why optimise input parameters? 

PhyCLIP’s user-defined parameters (_S_, _gamma_, _FDR_) can be calibrated across a range of input values to optimise the statistical properties of the clustering results so as to select an optimal parameter set and its associated clustering result. 

**Parameter optimisation criteria should be prioritised by the research question**, as the clustering resolution and cluster definition are dependent on the question, and therefore the degree of information required to capture variant ecological, epidemiological and/or evolutionary processes of interest. 

## How to determine the optimal input parameter set? 
For every clustering result of an input parameter set, PhyCLIP calculates the:  
1. Grand mean of the pairwise patristic distance distribution (_muPWD_) and its standard deviation
2. Mean of the inter-cluster distance (_muICD_) and its standard deviation
3. Percentage of sequences clustered (_%_)
4. Total number of clusters (_TC_)/Mean cluster size (_muCS_)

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

For high-resolution clustering (i.e. phylogenetic tree delineated into a large number of small, high confidence clusters with low average internal divergence, tolerating a higher number of unclustered sequences; in order of priority: min _muPWD_, max _muICD_, max _%_): 
```
$ phyclip.py --input_file </path/to/input_file.txt> --optimise high
```

For a more intermediate resolution (i.e. broadly defined clusters that are still well-separated but encompasses the majority of data in the tree; in order of priority: max _%_, min _muPWD_, max _muICD_): 
```
$ phyclip.py --input_file </path/to/input_file.txt> --optimise intermediate
```

Reccomended tips:
1. **We highly recommend users to collapse internal nodes with zero branch length as the topology of the tree is incorporated in the clustering construct (see [Usage guide](http://github.com/alvinxhan/PhyCLIP/wiki/III.-Usage-guide)).** You can do so by appending ```--collapse_zero_branch_length 1``` flag to the command above. 
2. **We also recommend users to root their input phylogeny appropriately.** You can either do so **BEFORE** running PhyCLIP by using some tree visualisation softwares such as [Figtree](http://tree.bio.ed.ac.uk/software/figtree/) **OR** through the ete3 libraries incorporated in PhyCLIP by using the ```--tree_outgroup <taxon>``` flag if you know the outgroup name.

After completing all analyses, PhyCLIP will additionally generate the following output files: 
* **cluster\_optimal\_parameter\_{_S_}\_{_FDR_}\_{_gamma_}\__{tree_filename}.txt** - Tab-delimited file detailing the cluster-ID of every clustered taxon for the optimal input parameter set denoted in the filename. 
* **tree\_optimal\_parameter\_{_S_}\_{_FDR_}\_{_gamma_}\__{tree_filename}.tre** - NEXUS tree with [FigTree](http://tree.bio.ed.ac.uk/software/figtree/) annotations of clusters for the optimal input parameter set denoted in the filename. 
* **pdftree\_optimal\_parameter\_{_S_}\_{_FDR_}\_{_gamma_}\__{tree_filename}.pdf** if ```--pdf_tree``` flag is called (see [Output files](http://github.com/alvinxhan/PhyCLIP/wiki/IV.-Output-files))

Alternatively, if you prefer to optimise with a different set of clustering statistics, you can do so by examining the **summary-stats_{input_text_filename}.txt** (see [Output files](http://github.com/alvinxhan/PhyCLIP/wiki/IV.-Output-files)) which summarizes these statistics for the range of parameter sets analysed. 