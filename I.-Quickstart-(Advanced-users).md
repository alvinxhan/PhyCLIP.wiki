**N.B. We highly encourage that you go through the ENTIRE MANUAL before starting your analysis.**

## Quickstart guide for advanced users

1. **Installation**  
* Install dependencies using [Anaconda](http://www.anaconda.com/download/).
  * **Python 2 only** (Users using Python 3 for base Conda environment can build a separate Python 2 environment - see [Installation](http://github.com/alvinxhan/PhyCLIP/wiki/II.-Installation))
``` 
$ conda install -c etetoolkit ete3
$ conda install -c anaconda cython
$ conda install numpy scipy statsmodels
```

* Install Gurobi (linear programming solver) using Anaconda as well. 
```
$ conda config --add channels http://conda.anaconda.org/gurobi
$ conda install gurobi
```

* Obtain Gurobi license.  
  Method I: If your machine is connected to the internet via a recognized academic domain (e.g. '.edu' addresss) 
    * Register a FREE account via https://www.gurobi.com/registration/academic-license-reg 
    * Login and access https://www.gurobi.com/downloads/end-user-license-agreement-academic/
    * Follow instructions on page to retrieve your license or go to [Installation](https://github.com/alvinxhan/PhyCLIP/wiki/II.-Installation) for more details.   
  
  Method II: If your machine is **NOT** connected via an academic domain but you can verify that you are an academic user.  
    * Email [key@gurobi.com](mailto:key@gurobi.com) and request peeps over at Gurobi to add your academic internet domain. 

* For __WINDOWS__ users, you may also need to compile C extensions using Microsoft Visual C++ Compiler for Python. You can install that from http://www.microsoft.com/en-us/download/details.aspx?id=44266.

* Download and install PhyCLIP 
```
$ cd /path/to/PhyCLIP-master/
$ python setup install 
```

2. **Input files**
* Phylogenetic tree in **NEWICK** format.  
  * Tip 1: Root your phylogenetic tree with an appropriate outgroup. You can do this graphically **BEFORE** running PhyCLIP by using [Figtree](http://tree.bio.ed.ac.uk/software/figtree/) **OR** append the flag ```--tree_outgroup <taxon>``` if you know which outgroup to root by when running PhyCLIP. If you are unsure of the appropriate outgroup, you may also root the tree by its mid-point node using the ```--midpoint``` flag.  
  * Tip 2: If your phylogenetic tree is bifurcating, check the largest branch length equivalent of a zero-branch-length internal node. If it is > 1e-6, append the flag ```--equivalent_zero_length <branch_length>```, replacing ```<branch_length>``` with your equivalent length in Step 3 when you run PhyCLIP. 

* Prepare the following PhyCLIP input text file to run various ranges of input parameters (see [Optimising-input-parameters](http://github.com/alvinxhan/PhyCLIP/wiki/V.-Optimising-input-parameters) for details).  
```
/path/to/input_newick_tree.nwk
3-10(1),0.05-0.20(0.05),1-3(0.5)
```

3. **Run PhyCLIP**  
* For intermediate-resolution clustering (i.e. broadly defined clusters that are still well-separated but encompasses the majority of data in the tree): 
```
$ phyclip.py --input_file </path/to/input_file.txt> --collapse_zero_branch_length 1 --pdf_tree --optimise intermediate 
```

* For high-resolution clustering (i.e. phylogenetic tree delineated into a large number of small, high confidence clusters with low average internal divergence, tolerating a higher number of unclustered sequences):  
```
$ phyclip.py --input_file </path/to/input_file.txt> --collapse_zero_branch_length 1 --pdf_tree --optimise high
```  
**Tip**: Add ```--subsume_subclusters 1``` flag if you want subsume any subclusters into their parent clusters without violating the stipulated statistical framework. This helps should you want to avoid over-delineation (e.g. nomenclature building).  

N.B. The command in either case above will collapse internal nodes with zero branch lengths. See [Usage-guide](http://github.com/alvinxhan/PhyCLIP/wiki/III.-Usage-guide) to understand why this is recommended. 

4. **Analyse results** 
* Open **pdftree_optimal_parameter_{S}_{FDR}_{gamma}__{tree_filename}.pdf** for quick check of the clustering output with the optimal set of input parameter. 
* Alternatively, if you are using [Figtree](http://tree.bio.ed.ac.uk/software/figtree/), you can also check the output annotated NEXUS tree file **tree_optimal_parameter_{S}_{FDR}_{gamma}__{tree_filename}.tre**
* A text file listing your sequences and their respective cluster-ID can be found in **cluster_optimal_parameter_{S}_{FDR}_{gamma}__{tree_filename}.txt**
* If the clustering result with the optimal set of input parameter is unsatisfactory, you can examine the **summary-stats_{input_text_filename}.txt** file to determine which parameter set ran generated a more ideal clustering result for you (see [Output files](http://github.com/alvinxhan/PhyCLIP/wiki/IV.-Output-files) and [Optimising-input-parameters](http://github.com/alvinxhan/PhyCLIP/wiki/V.-Optimising-input-parameters) for more details).