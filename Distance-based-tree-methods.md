This page describes some methods which can turn a [PHYLIP distance matrix](https://www.mothur.org/wiki/Phylip-formatted_distance_matrix) into a [Newick-format tree](https://evolution.genetics.washington.edu/phylip/newicktree.html).



## BIONJ (CLI)

[BIONJ: an improved version of the NJ algorithm based on a simple model of sequence data](https://doi.org/10.1093/oxfordjournals.molbev.a025808)


BIONJ is implemented in a [command line tool](http://www.atgc-montpellier.fr/bionj/download.php) which you can compile like this:
```bash
gcc BIONJ.c -O3 -o bionj
```

Then build a tree like this:
```bash
bionj verticall.phylip verticall.newick
```

After building the tree, I like to do some final tweaks in R:
```R
library(ape)
library(phangorn)
tree <- read.tree("verticall.newick")            # load in the tree
tree$edge.length <- pmax(tree$edge.length, 0.0)  # set any negative branch lengths to zero
tree <- midpoint(tree)                           # midpoint-root the tree
write.tree(tree, "verticall.newick")             # save the tree to file in Newick format
```



## BIONJ (ape)

BIONJ is also [implemented in ape](https://search.r-project.org/CRAN/refmans/ape/html/bionj.html), so you can do the whole process (tree building and final tweaks) in R:
```r
library(ape)
library(phangorn)
distances <- readDist("verticall.phylip")        # load in the distance matrix
tree <- bionj(distances)                         # build a tree using BIONJ
tree$edge.length <- pmax(tree$edge.length, 0.0)  # set any negative branch lengths to zero
tree <- midpoint(tree)                           # midpoint-root the tree
write.tree(tree, "verticall.newick")             # save the tree to file in Newick format
```



## FastME v1 (ape)

[Fast and Accurate Phylogeny Reconstruction Algorithms Based on the Minimum-Evolution Principle](https://link.springer.com/chapter/10.1007/3-540-45784-4_27)

Like BIONJ, this method is [implemented in ape](https://search.r-project.org/CRAN/refmans/ape/html/fastme.html) so can be run in R:
```r
library(ape)
library(phangorn)
distances <- readDist("verticall.phylip")        # load in the distance matrix
tree <- fastme.bal(distances)                    # build a tree using FastME v1
tree$edge.length <- pmax(tree$edge.length, 0.0)  # set any negative branch lengths to zero
tree <- midpoint(tree)                           # midpoint-root the tree
write.tree(tree, "verticall.newick")             # save the tree to file in Newick format
```



## FastME v2 (CLI)

[FastME 2.0: A Comprehensive, Accurate, and Fast Distance-Based Phylogeny Inference Program](https://doi.org/10.1093/molbev/msv150)

FastME v2 adds additional bells and whistles to the FastME algorithm. It is implemented in a [command line tool](https://gite.lirmm.fr/atgc/FastME/) which I run like this:
```bash
fastme --method B --nni B --spr -i verticall.phylip -o verticall.newick -I verticall.info
```
One option I did _not_ include was `-q`, where FastME looks for and attempts to correct violations of the triangle inequality. While this might yield better trees, it seems to scale exponentially, and is therefore only appropriate for small datasets (e.g. <100 genomes).

As before, you can follow up with tweaks in R:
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
