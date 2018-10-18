PhyCLIP requires the user to provide a phylogenetic tree and 3 parameters: 
1. Minimum number of sequences (_S_) that can be quantified as a cluster.
2. False discovery rate (_FDR_) to infer that the diversity observed for every combinatorial pair of output clusters is significantly distinct from one another.
3. Multiple of deviations (_gamma_) from the grand median of the mean pairwise sequence patristic distance that 3. defines the within-cluster divergence limit.

# How to use PhyCLIP?
## Step 0: Rooting your phylogenetic tree. 
As PhyCLIP incorporates topological information of the tree for clustering, prior to running PhyCLIP, we advise that you **root** your input phylogenetic tree with the appropriate outgroup, or if you are unsure, by its mid-point. 

You can use tree visualisation programs such as [FigTree](http://tree.bio.ed.ac.uk/software/figtree/) for tree rooting **BEFORE** running PhyCLIP. Note that the input phylogenetic tree must be in the **NEWICK** format. You can use Figtree as well for file type conversion. 

Alternatively, you can also root the tree using the ete3 libraries incorporated in PhyCLIP by including the ```--tree_outgroup <taxon>``` flag if you know the name of your outgroup, or use ```--midpoint``` by its mid-point node. 

## Step 1: Prepare input file. 

Prepare the input text file indicating the path of your phylogenetic tree and the list of parameter sets to run in the following format: 
```
/path/to/input_newick_tree.nwk
S,FDR,gamma
...

E.g. (input_example.txt in examples/ folder): 
examples/example.nwk
3,0.2,2
5,0.2,1
```

You can (**and should**) choose to run PhyCLIP over a range of input parameters. This is useful if you would like to obtain the cluster configuration by the **optimal input parameters** (see [Optimising-input-parameters](https://github.com/alvinxhan/PhyCLIP/wiki/V.-Optimising-input-parameters) for details.). For example, if you choose to test _S_ = 3-10 (increasing by 1), _FDR_ = 0.05-0.20 (increasing by 0.05) and _gamma_ = 1-3 (increasing by 0.5), generate the following input text file:  
```
/path/to/input_newick_tree.nwk
3-10(1),0.05-0.20(0.05),1-3(0.5)
```

## Step 2: Running PhyCLIP

### Minimally-required command
```
$ phyclip.py --input_file </path/to/input_file.txt>
```

### Collapsing internal nodes with zero branch length
As mentioned above, the topology of the tree is incorporated in the clustering construct. As such, internal nodes with zero branch lengths, usually arising as representatives of polytomies in bifurcating trees, may lead to erroneous clustering and over-delineation. For example: 

[[https://github.com/alvinxhan/PhyCLIP/blob/master/doc/comparison_collapse.png]]

PhyCLIP allows the user to collapse all internal nodes with zero branch lengths prior to clustering. By default, any internal node with branch length <= 1e-6 is rounded to zero. You can do so by flagging: 
```
$ phyclip --input_file </path/to/input_file.txt> --collapse_zero_branch_length {0,1}
``` 

You may modify the maximum patristic distance to be rounded to zero by using the ```--equivalent_zero_length <float>``` flag. 

### Subsuming sub-clusters 
There may be cases where PhyCLIP is sensitive to clustering clades that minimally satisfies the minimum cluster size threshold (_S_). Note that these supposedly over-delineated clusters are **NOT** errorneous results but optimal clusters that satisfy the same statistical requisites as the others.  

Nonetheless, PhyCLIP provides the user the option to subsume such sub-clusters into their parent clade to better facilitate higher level interpretation, subject to if the statistical framework of the original output is maintained.  

There are two such options available:  

1. Minimum cluster size threshold sensitivity-induced clusters
  ```
  $ phyclip --input_file </path/to/input_file.txt> --subsume_sensitivity_induced_clusters {0,1(default)}
  ```
  PhyCLIP will subsume any sub-clusters <25-th percentile (default) of the output cluster size distribution if the statistical framework of the original output is maintained. You may change the percentile using ```--sensitivity_percentile {INT}``` flag.

2. **ALL** sub-clusters 
  ```
  $ phyclip --input_file </path/to/input_file.txt> --subsume_subclusters {0(default),1}
  ```
  PhyCLIP subsumes all sub-clusters into their parent clade if the statistical framework of the original output is maintained. 

N.B. If you flag both options above, PhyCLIP will first subsume the sensitivity-induced clusters, reassess the distribution of the clusters, then proceed with subsuming all sub-clusters based on the revised clusters.

### Treeinfo file 
As data parsing and statistical calculations may take some time, PhyCLIP generates a **{tree_filename}\_treeinfo.txt** file by default when analysing a new phylogenetic tree. This file allows you to quicken the analysis of the SAME tree in future runs. 

```
$ phyclip --input_file </path/to/input_file.txt> --treeinfo </path/to/{tree_filename}_treeinfo.txt>
```

Depending on the size of your phylogenetic tree, the filesize of *_treeinfo.txt may be quite large. You can choose **NOT** to generate the *_treeinfo.txt file by: 

```
$ phyclip --input_file </path/to/input_file.txt> --no_treeinfo
``` 

### Annotated tree file in PDF format
Apart from the standard output files, you can additionally obtain an annotated tree in PDF format by:  
```
$ phyclip.py --input_file </path/to/input_file.txt> --pdf_tree 
```

Note that this is **NOT** available if you are running PhyCLIP on a machine without an X server (If you really want an annotated PDF tree, there is a workaround - see https://github.com/etetoolkit/ete/issues/101). For more information on the outputs generated by PhyCLIP, go to [Output files](http://github.com/alvinxhan/PhyCLIP/wiki/IV.-Output-files).

### Statistical methods
PhyCLIP currently supports two ways to calculate robust estimator of scale (i.e. deviations) of a distribution: (i) median absolute deviation (MAD) and (ii) Qn measure (see [Rousseeuw & Croux, 1993](http://www.tandfonline.com/doi/abs/10.1080/01621459.1993.10476408)). **By default, PhyCLIP uses Qn** which is as robust as MAD (i.e. 50% breakdown point) but is calculated solely using the differences between the values in the distribution without needing a location estimate (i.e. no assumptions of centrality). It has also been proven to be statistically more efficient in both Gaussian and non-Gaussian distributions compared to MAD. 

On the other hand, PhyCLIP performs hypothesis testing on the pairwise patristic distance distributions between every pairwise combination of clusters to infer their separateness. The current implementation of PhyCLIP either uses the putative Kolmogorov-Smirnov (KS) test or the Kuiper's test. Although both tests are nonparameteric, **PhyCLIP uses Kuiper’s test by default** as its statistic incorporates both the greatest positive and negative deviations between the two distributions whereas the KS test statistic is defined only by their maximum difference. As a result, the Kuiper’s test becomes equally sensitive to differences to the tails as well as the median of the distributions but the KS test works best when the distributions differ mostly at the median. 

We reccomend that you do **NOT** change the default statistical methods. However, PhyCLIP does allow the user to change them to her preferred choice by:
* Estimator of scale/Deviation: 
```
$ phyclip --input_file </path/to/input_file.txt> --gam_method {MAD,Qn(default)}
```

* Hypothesis testing: 
```
$ phyclip --input_file </path/to/input_file.txt> --hypo_test {Kuiper(default),KolSmi}
```

### Threads 
By default, PhyCLIP uses all available CPUs in your machine to speed up the pre-ILP data parsing and statistical evaluation of the input phylogeny. You can change the number of CPUs used by: 
```
$ phyclip --input_file </path/to/input_file.txt> --threads {INT}
```