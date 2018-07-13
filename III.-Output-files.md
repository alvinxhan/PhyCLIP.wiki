For **each input parameter set** (_S_, _FDR_, _gamma_), PhyCLIP outputs the following files:  
1. **cluster\_{gam\_method}\_{hypo\_test}\_{sol\_index}_{_S_}\_{_FDR_}\_{_gamma_}\_{tree_filename}.txt** - Tab-delimited file detailing the cluster-ID of every clustered taxon for the input (_S_, _FDR_, _gamma_) parameter set denoted in the filename. 

2. **tree\_{gam\_method}\_{hypo\_test}\_{sol\_index}\_{_S_}\_{_FDR_}\_{_gamma_}\_{tree_filename}.tre** - NEXUS tree with [FigTree](http://tree.bio.ed.ac.uk/software/figtree/) annotations of clusters for the input (_S_, _FDR_, _gamma_) parameter set denoted in the filename.

Additionally, PhyCLIP also outputs following files for **each run**:  
* **summary-stats_{input_text_filename}.txt** - Tab-delimited file summarizing the clustering statistics (e.g. % clustered, grand mean pairwise patristic distance of clusters and its dispersion, etc.) of **ALL** parameter sets.  
* **IF** ```--optimise``` flag is called (see [Optimising input parameters](http://github.com/alvinxhan/PhyCLIP/wiki/IV.-Optimising-input-parameters)): 
   * **cluster\_optimal\_parameter\_{_S_}\_{_FDR_}\_{_gamma_}\__{tree_filename}.txt** - same as cluster file above but for the optimal input parameter set. 
   * **tree\_optimal\_parameter\_{_S_}\_{_FDR_}\_{_gamma_}\__{tree_filename}.tre** - same as annotated NEXUS tree file above but for the optimal input parameter set. 
   * **pdftree\_optimal\_parameter\_{_S_}\_{_FDR_}\_{_gamma_}\__{tree_filename}.pdf** if ```--pdf_tree``` flag is called (see below)

## Annotated tree file in PDF format 
You can retrieve an annotated tree file (**pdftree\_{gam\_method}\_{hypo\_test}\_{sol\_index}\_{_S_}\_{_FDR_}\_{_gamma_}\_{tree_filename}.pdf**) in PDF format by appending the flag: 
```
$ phyclip.py --input_file </path/to/input_file.txt> --pdf_tree 
``` 

## cluster_ file 
Each line of **cluster\_{gam\_method}\_{hypo\_test}\_{sol\_index}_{_S_}\_{_FDR_}\_{_gamma_}\_{tree_filename}.txt** or **cluster\_optimal\_parameter\_{_S_}\_{_FDR_}\_{_gamma_}\__{tree_filename}.txt** contain the following tab-delimited information over 4 columns (in order):  
1. Cluster-ID 
2. Sequence name 
3. Original (desecendant) Cluster-ID subsumed if ```--subsume_sensitivity_induced_clusters 1``` is flagged (see [Usage guide](http://github.com/alvinxhan/PhyCLIP/wiki/II.-Usage-guide) for more information)
4. Original (descendant) Cluster-ID subsumed if ```--subsume_subclusters 1``` is flagged (see [Usage guide](http://github.com/alvinxhan/PhyCLIP/wiki/II.-Usage-guide) for more information)

