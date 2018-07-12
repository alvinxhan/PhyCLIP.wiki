## Step 0: Rooting your phylogenetic tree. 
As PhyCLIP incorporates topological information of the tree for clustering, prior to running PhyCLIP, we advise that you **root** your input phylogenetic tree with the appropriate outgroup,or if you are unsure, by its mid-point. You can use programs such as [FigTree](http://tree.bio.ed.ac.uk/software/figtree/) for tree rooting. Note that the input phylogenetic tree must be in the **NEWICK** format. You can use Figtree as well for file type conversion. 

## Step 1: Prepare input file. 

Prepare the input text file indicating the path of your phylogenetic tree and the list of parameter sets to run in the following format: 
```
/path/to/input_newick_tree.nwk
Min cluster size, FDR, gamma
...

E.g. (input_example.txt in examples/ folder): 
examples/example.nwk
3,0.2,2
5,0.2,1
```

## Step 2: Running PhyCLIP

### Basic command
```
$ phyclip.py --input_file </path/to/input_file.txt>
```

### Collapsing nodes with zero branch lengths 
As mentioned before, the topology of the tree is incorporated in the clustering construct. As such, internal nodes with zero branch lengths, usually arising from bifurcating trees, may sometimes lead to erroneous clustering. For example: 

PhyCLIP allows the user to collapse all internal nodes with zero branch lengths prior to clustering. By default, any internal node with branch length <= 1e-7 is rounded to zero. You can do so by flagging: 
```
$ phyclip --input_file </path/to/input_file.txt> --collapse_zero_branch_lengths 1
``` 

You can modify the maximum patristic distance to be rounded to zero by using the ```--equivalent_zero_length <float>``` flag. 
