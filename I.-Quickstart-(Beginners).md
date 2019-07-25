**N.B. We highly encourage that you go through the ENTIRE MANUAL before starting your analysis.**

_This quickstart guide is meant for beginners who are inexperienced with terminal/command prompt operations. For the quickstart guide written for advanced users, go [here](https://github.com/alvinxhan/PhyCLIP/wiki/I.-Quickstart-(Advanced-users))._

## Quickstart for beginners

### Installation 

PhyCLIP requires several dependencies to be pre-installed. These dependencies can be easily installed by using a package manager such as [Anaconda](https://www.anaconda.com/). 

  1. Go to [https://www.anaconda.com/download/](https://www.anaconda.com/download/) to download and install the **Python 2.7 version of Anaconda** for your operating system.  
  
  <center><img src="https://github.com/alvinxhan/PhyCLIP/blob/master/doc/quickbeg_01.jpg" width="600"/></center>  
  
  2. Once Anaconda is installed, open **terminal for Linux and Mac OS** or **Anaconda prompt for Windows (instead of regular command prompt)** and install the dependencies by typing the following commands (one line at a time): 
``` 
$ conda install -c etetoolkit ete3  
$ conda install -c anaconda cython  
$ conda install numpy scipy statsmodels  
```
  
  For Mac OS, you can find terminal under Applications > Utilities:  
  <center><img src="https://github.com/alvinxhan/PhyCLIP/blob/master/doc/mac_01.jpg" width="500"/></center>  
  
  For Windows:  
  <center><img src="https://github.com/alvinxhan/PhyCLIP/blob/master/doc/windows_01.jpg" width="500"/></center>  
    
  3. Next, install Gurobi (linear programming solver) via Anaconda as well. In the same terminal/Anconda prompt window, type the following commands (again, one line at a time):    
```
$ conda config --add channels http://conda.anaconda.org/gurobi
$ conda install gurobi
```

  4. Gurobi is **freely available for users from an academic institutiion** (i.e. your machine is connected to the internet via a recognised academic domain such as an '.edu' address). To obtain the academic Gurobi license:  

  * Register for a *free* account via [https://www.gurobi.com/registration/academic-license-reg](http://www.gurobi.com/registration/academic-license-reg).  

  * Login and access [https://www.gurobi.com/downloads/end-user-license-agreement-academic](https://www.gurobi.com/downloads/end-user-license-agreement-academic) to request for a free academic license. You should arrive at the following page:  
    <center><img src="https://github.com/alvinxhan/PhyCLIP/blob/master/doc/quickbeg_02.jpg" width="600"/></center>  
    
  * Copy the license command and paste it in a new terminal/command prompt window. **This step will only work if your machine is connected to the internet via an academic domain**.    
    <center><img src="https://github.com/alvinxhan/PhyCLIP/blob/master/doc/quickbeg_03.jpg" width="600"/></center>
    
  For a Mac or Linux machine, open a new terminal window:
    <center><img src="https://github.com/alvinxhan/PhyCLIP/blob/master/doc/quickbeg_04.jpg" width="600"/></center>
    
  For a Windows machine, open a new Anaconda prompt window:
    <center><img src="https://github.com/alvinxhan/PhyCLIP/blob/master/doc/windows_02.jpg" width="600"/></center>
  

  * If your machine is **NOT** connected via a recognised academic domain but you can verify that you are an academic user, email [key@gurobi.com](mailto:key@gurobi.com) to add your internet domain. 
  
  5. (__WINDOWS__ users only) You may also need to compile C extensions using Microsoft Visual C++ Compiler for Python. You can install that from http://www.microsoft.com/en-us/download/details.aspx?id=44266.

  6. Download and install PhyCLIP via a new terminal/command prompt window. 
  ```
  $ cd /path/to/PhyCLIP-master/
  $ python setup install 
  ```

### Usage

**1. Prepare input files. PhyCLIP minimally requires 2 input files**: 
  * Rooted phylogenetic tree in **NEWICK** format. There are two ways to root your tree:  
    i. You can do this graphically **BEFORE running PhyCLIP** by using [Figtree](http://tree.bio.ed.ac.uk/software/figtree/).  
    ii. Append the flag ```--tree_outgroup <outgroup name>``` if you know which outgroup to root **in Step 2 below WHEN running PhyCLIP**. If you are unsure of the appropriate outgroup, you may also root the tree by its mid-point node using the ```--midpoint``` flag instead.  
    
      **IMPORTANT**: If your phylogenetic tree is bifurcating, check the largest branch length equivalent of a zero-branch-length internal node. If it is > 1e-6, append the flag ```--equivalent_zero_length <branch_length>```, replacing ```<branch_length>``` with your equivalent length in Step 2 below when you run PhyCLIP. 

  * Input text file. Prepare the following PhyCLIP input text file to run various ranges of input parameters (see [Optimising-input-parameters](http://github.com/alvinxhan/PhyCLIP/wiki/V.-Optimising-input-parameters) for details).  
```
/path/to/input_newick_tree.newick
2-10(1),0.05-0.20(0.05),1-3(0.5)
```

**2. Run PhyCLIP. Open a new terminal or Anaconda prompt window and type either of the following command**:
  * For intermediate-resolution clustering (i.e. broadly defined clusters that are still well-separated but encompasses the majority of data in the tree): 
```
$ phyclip.py --input_file </path/to/input_file.txt> --collapse_zero_branch_length 1 --pdf_tree --optimise intermediate 
```

  * For high-resolution clustering (i.e. phylogenetic tree delineated into a large number of small, high confidence clusters with low average internal divergence, tolerating a higher number of unclustered sequences): 
```
$ phyclip.py --input_file </path/to/input_file.txt> --collapse_zero_branch_length 1 --pdf_tree --optimise high
```

  **Tip**: Add ```--subsume_subclusters 1``` flag if you want subsume any subclusters into their parent clusters without violating the stipulated statistical framework. This helps should you want to avoid over-delineation (e.g. nomenclature building).  

  N.B. The command in both cases above will collapse internal nodes with zero branch lengths. See [Usage-guide](http://github.com/alvinxhan/PhyCLIP/wiki/III.-Usage-guide) to understand why this is recommended. 
 
  Example:  
  <center><img src="https://github.com/alvinxhan/PhyCLIP/blob/master/doc/quickbeg_05.jpg"/></center>
  
<br><br>
**3. Analyse results. All result files will be created in the same folder containing the input text file.**  

  Note: {S} = minimum number of taxa in a cluster; {FDR} = false discovery rate of clusters with statistically distinct pairwise patristic distance distributions; {gamma} = allowable absolute deviations from the grand median pairwise patristic distance that defines the within-cluster divergence limit. 
  * Open **pdftree\_optimal\_parameter\_{S}\_{FDR}\_{gamma}\_{tree_filename}.pdf** for quick check of the clustering output with the optimal set of input parameter. 
  * Alternatively, if you are using [Figtree](http://tree.bio.ed.ac.uk/software/figtree/), you can also check the output annotated NEXUS tree file **tree\_optimal\_parameter\_{S}\_{FDR}\_{gamma}\_{tree\_filename}.tre**
  * A text file listing your sequences and their respective cluster-ID can be found in **cluster\_optimal\_parameter\_{S}\_{FDR}\_{gamma}\_{tree\_filename}.txt**
  * If the clustering result with the optimal set of input parameter is unsatisfactory, you can examine the **summary-stats\_{input\_text\_filename}.txt** file to determine which parameter set ran generated a more ideal clustering result for you (see [Output files](http://github.com/alvinxhan/PhyCLIP/wiki/IV.-Output-files) and [Optimising-input-parameters](http://github.com/alvinxhan/PhyCLIP/wiki/V.-Optimising-input-parameters) for more details).