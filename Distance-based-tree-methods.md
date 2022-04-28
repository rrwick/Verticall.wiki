This page describes some methods which can turn a [PHYLIP distance matrix](https://www.mothur.org/wiki/Phylip-formatted_distance_matrix) into a [Newick-format tree](https://evolution.genetics.washington.edu/phylip/newicktree.html).



## BIONJ

[BIONJ: an improved version of the NJ algorithm based on a simple model of sequence data](https://doi.org/10.1093/oxfordjournals.molbev.a025808)

This method is [implemented in ape](https://search.r-project.org/CRAN/refmans/ape/html/bionj.html), making it easy to carry out in R:
```r
library(ape)
library(phangorn)
distances <- readDist("verticall.phylip")        # load in the distance matrix
tree <- bionj(distances)                         # build a tree using BIONJ
tree$edge.length <- pmax(tree$edge.length, 0.0)  # set any negative branch lengths to zero
tree <- midpoint(tree)                           # midpoint-root the tree
write.tree(tree, "verticall.newick")             # save the tree to file in Newick format
```



## FastME v1

[Fast and Accurate Phylogeny Reconstruction Algorithms Based on the Minimum-Evolution Principle](https://link.springer.com/chapter/10.1007/3-540-45784-4_27)

Like BIONJ, this method is [implemented in ape](https://search.r-project.org/CRAN/refmans/ape/html/fastme.html):
```r
library(ape)
library(phangorn)
distances <- readDist("verticall.phylip")        # load in the distance matrix
tree <- fastme.bal(distances)                    # build a tree using FastME v1
tree$edge.length <- pmax(tree$edge.length, 0.0)  # set any negative branch lengths to zero
tree <- midpoint(tree)                           # midpoint-root the tree
write.tree(tree, "verticall.newick")             # save the tree to file in Newick format
```



## FastME v2

[FastME 2.0: A Comprehensive, Accurate, and Fast Distance-Based Phylogeny Inference Program](https://doi.org/10.1093/molbev/msv150)

```bash
fastme --method B --nni B --spr -i verticall.phylip -o verticall.newick -I verticall.info
```
```R
library(ape)
library(phangorn)
tree <- read.tree("verticall.newick")            # load in the tree
tree$edge.length <- pmax(tree$edge.length, 0.0)  # set any negative branch lengths to zero
tree <- midpoint(tree)                           # midpoint-root the tree
write.tree(tree, "verticall.newick")             # save the tree to file in Newick format
```



## Performance




## Rooting

In the above examples I use midpoint rooting, which is [implemented in phangorn](https://search.r-project.org/CRAN/refmans/phangorn/html/midpoint.html) and works well in many scenarios. If your tree has an outgroup, then midpoint rooting will likely place the root between the outgroup and your other samples, which is good.

If your tree doesn't have an outgroup, then you might want to consider minimum variance rooting, which aims to minimise the variance of root-to-tip distances ([paper](https://doi.org/10.1371/journal.pone.0182238), [tool](https://github.com/uym2/MinVar-Rooting)).
