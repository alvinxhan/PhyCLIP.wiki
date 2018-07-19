For **each input parameter set** (_S_, _FDR_, _gamma_), PhyCLIP outputs the following files:  
1. **cluster\_{gam\_method}\_{hypo\_test}\_{sol\_index}_{_S_}\_{_FDR_}\_{_gamma_}\_{tree_filename}.txt** - Tab-delimited file detailing the cluster-ID of every clustered taxon for the input (_S_, _FDR_, _gamma_) parameter set denoted in the filename. 

2. **tree\_{gam\_method}\_{hypo\_test}\_{sol\_index}\_{_S_}\_{_FDR_}\_{_gamma_}\_{tree_filename}.tre** - NEXUS tree with [FigTree](http://tree.bio.ed.ac.uk/software/figtree/) annotations of clusters for the input (_S_, _FDR_, _gamma_) parameter set denoted in the filename.

Additionally, PhyCLIP also outputs following files for **each run**:  
* **summary-stats_{input_text_filename}.txt** - Tab-delimited file summarizing the clustering statistics (e.g. % clustered, grand mean pairwise patristic distance of clusters and its dispersion, etc.) of **ALL** parameter sets.  
* **IF** ```--optimise``` flag is called (see [Optimising input parameters](http://github.com/alvinxhan/PhyCLIP/wiki/V.-Optimising-input-parameters)): 
   * **cluster\_optimal\_parameter\_{_S_}\_{_FDR_}\_{_gamma_}\__{tree_filename}.txt** - same as cluster file above but for the optimal input parameter set. 
   * **tree\_optimal\_parameter\_{_S_}\_{_FDR_}\_{_gamma_}\__{tree_filename}.tre** - same as annotated NEXUS tree file above but for the optimal input parameter set. 
   * **pdftree\_optimal\_parameter\_{_S_}\_{_FDR_}\_{_gamma_}\__{tree_filename}.pdf** if ```--pdf_tree``` flag is called (see below)

## Annotated tree file in PDF format 
You can retrieve an annotated tree file (**pdftree\_{gam\_method}\_{hypo\_test}\_{sol\_index}\_{_S_}\_{_FDR_}\_{_gamma_}\_{tree_filename}.pdf**) in PDF format by appending the flag: 
```
$ phyclip.py --input_file </path/to/input_file.txt> --pdf_tree 
``` 

Note that this is **NOT** available if you are running PhyCLIP on a machine without an X server (If you really want an annotated PDF tree, there is a workaround - see https://github.com/etetoolkit/ete/issues/101).

## cluster_*.txt file 
Each line of a **cluster\_*.txt** contains the following tab-delimited information over 4 columns (in order):  
1. Cluster-ID 
2. Sequence name 
3. Original (desecendant) Cluster-ID subsumed if ```--subsume_sensitivity_induced_clusters 1``` is flagged (see [Usage guide](http://github.com/alvinxhan/PhyCLIP/wiki/III.-Usage-guide) for more information)
4. Original (descendant) Cluster-ID subsumed if ```--subsume_subclusters 1``` is flagged (see [Usage guide](http://github.com/alvinxhan/PhyCLIP/wiki/III.-Usage-guide) for more information)

## tree_*.txt file 
These tree files are in NEXUS format and annotated with cluster-ID and subtree/node-ID information. The file is written to be opened in [FigTree](http://tree.bio.ed.ac.uk/software/figtree/). 

## summary-stats_*.txt file 
The **summary-stats_*.txt** file is tab-delimited and contains the summary statistics of the clustering output for every parameter set ran in a single session. In order, the information found in each column is as follows: 
1. Phylogenetic tree filename
2. Minimum cluster size (_S_)
3. _FDR_
4. _gamma_ 
5. Hypothesis test method used (Kuiper or Kolmogorov-Smirnov[KS])
6. Estimator of scale (i.e. Deviation) used (Median absolute deviation[MAD] or Qn)
7. FDR-corrected p-values conducted pre- or post- filtering for minimum cluster size (_S_)
8. Within-cluster divergence limit (_WCL_)
9. Solution index (if there are multiple solutions, starts from 0) 
10. % of prior sequences clustered by PhyCLIP (ONLY if you implemented a prior [see [Prior clusters](http://github.com/alvinxhan/PhyCLIP/wiki/VI.-Prior-clusters)])
11. Number of clustered sequences 
12. Total number of sequences in tree
13. % of sequences clustered by PhyCLIP
14. Total number of clusters
15. Mean output cluster size
16. Standard deviation of output cluster size distribution 
17. Median output cluster size 
18. Median absolute deviation of cluster size distribution 
19. Smallest output cluster size 
20. Largest output cluster size 
21. Grand mean of mean pairwise sequence patristic distance across all output clusters 
22. Standard deviation of mean pairwise sequence patristic distance distribution 
23. Grand mean of median pairwise sequence patristic distance across all output clusters 
24. Standard deviation of median pairwise sequence patristic distance distribution
25. Lowest mean pairwise sequence patristic distance
26. Highest mean pairwise sequence patristic distance
27. Mean inter-cluster patristic distance 
28. Standard deviation of inter-cluster patristic distance distribution 
29. Median inter-cluster patristic distance 
30. Median absolute deviation of inter-cluster patristic distance distribution 
31. Lowest inter-cluster patristic distance
32. Highest inter-cluster patristic distance 
33. Solver version

## Treeinfo file 
This is technically **NOT** an output file. As pre-ILP data parsing and statistical calculations may take some time, PhyCLIP generates a {tree_filename}_treeinfo.txt file by default when analysing a new phylogenetic tree. This file allows you to quicken the analysis of the SAME tree in future runs.
```
$ phyclip --input_file </path/to/input_file.txt> --treeinfo </path/to/{tree_filename}_treeinfo.txt>
```

Depending on the size of your phylogenetic tree, the filesize of *_treeinfo.txt may be quite large. You can choose NOT to generate the *_treeinfo.txt file by:
```
$ phyclip --input_file </path/to/input_file.txt> --no_treeinfo
```