There are two main approaches you can take to build a tree using Verticall:
1. [[Distance tree]]: use all pairwise comparisons in a set of assemblies to produce a distance matrix, which can be used to build a distance tree.
2. [[ML tree]]: compare each assembly to a reference genome to mask horizontally acquired regions from a whole-genome pseudo-assembly, which can be used to build a ML tree.

Take a look at their wiki pages for a more detailed discussion of each approach. Short versions of each method are below.



## Distance tree

* Requirements:
  * An assembly for each of your genomes in FASTA format.
    * Sample names are taken from the assembly filenames – e.g. `Sample_123.fasta` is good, `assembly.fasta` is bad.
    * The assemblies cannot contain ambiguous bases. You can use [[Verticall repair]] to split contigs at ambiguous bases if necessary.
* Step 1: perform all pairwise comparisons with [[Verticall pairwise]]:
  * `verticall pairwise -i assembly_dir -o verticall.tsv`
* Step 2: produce a [PHYLIP distance matrix](https://www.mothur.org/wiki/Phylip-formatted_distance_matrix) with [[Verticall matrix]]:
  * `verticall matrix -i verticall.tsv -o verticall.phylip`
* Step 3: build a tree with using a distance-based algorithm such as [FastME](http://www.atgc-montpellier.fr/fastme/).



## ML tree
* Requirements:
  * An assembly for each of your genomes in FASTA format.
    * Sample names are taken from the assembly filenames – e.g. `Sample_123.fasta` is good, `assembly.fasta` is bad.
    * The assemblies cannot contain ambiguous bases. You can use [[Verticall repair]] to split contigs at ambiguous bases if necessary.
  * A reference sequence in FASTA format.
    * Naming this `Reference.fasta` is recommended.
    * The reference must contain only one sequence and cannot contain ambiguous bases.
  * A whole-genome pseudo-alignment in FASTA format.
    * This must contain the full reference sequence – i.e. both variant and invariant sites must be included.
    * If you have reads for your genomes, a `clean.full.aln` alignment file from [Snippy](https://github.com/tseemann/snippy) works well.
    * If you don't have reads for your genomes, the `generate_ska_alignment.py` script in [Gubbins](https://github.com/nickjcroucher/gubbins/blob/master/docs/gubbins_manual.md#input-files-and-workflow) can make a suitable alignment.
* Step 1: perform pairwise comparisons of each assembly to the reference with [[Verticall pairwise]]:
  * `verticall pairwise -i assembly_dir -o verticall.tsv -r Reference.fasta`
* Step 2: mask horizontal regions using [[Verticall mask]]:
  * `verticall mask -i verticall.tsv -a alignment.fasta -o masked_alignment.fasta`
* Step 3: build a tree with using an ML algorithm such as [RAxML-NG](https://github.com/amkozlov/raxml-ng).
