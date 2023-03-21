This page illustrates the [[Verticall pairwise]] process using a real pair of assemblies:
* [A388](https://www.ncbi.nlm.nih.gov/biosample/SAMEA1466008): an _Acinetobacter baumannii_ isolate from Greece
* [A83](https://www.ncbi.nlm.nih.gov/biosample/SAMEA1466082): an _Acinetobacter baumannii_ isolate from Australia

Unlike in the previous two examples, these are fragmented Illumina-only assemblies.



## Distribution

Here is the distance distribution with the smoothing and partitioning shown:
<p align="center"><picture><source srcset="https://github.com/rrwick/Verticall/wiki/images/example_3_distribution-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Verticall/wiki/images/example_3_distribution.png" alt="Example 3 distribution" width="70%"></picture></p>

These two genomes are very closely related in the vertically-inherited parts of their genomes - the majority of the sliding windows have zero differences. So most of the distribution's mass is pushed up against the left side.

There is horizontal content in this distribution, but you have to zoom way down on the y-axis to see it:
<p align="center"><picture><source srcset="https://github.com/rrwick/Verticall/wiki/images/example_3_distribution_zoomed-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Verticall/wiki/images/example_3_distribution_zoomed.png" alt="Example 3 distribution - zoomed" width="70%"></picture></p>


## Painted alignments

<p align="center"><picture><source srcset="https://github.com/rrwick/Verticall/wiki/images/example_3_painted_alignments-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Verticall/wiki/images/example_3_painted_alignments.png" alt="Example 3 painted alignments" width="100%"></picture></p>



## Painted contigs

Here is A388, the first assembly:
<p align="center"><picture><source srcset="https://github.com/rrwick/Verticall/wiki/images/example_3_painted_contigs_A388-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Verticall/wiki/images/example_3_painted_contigs_A388.png" alt="Example 3 painted contigs A388" width="100%"></picture></p>

And here is A83, the second assembly:
<p align="center"><picture><source srcset="https://github.com/rrwick/Verticall/wiki/images/example_3_painted_contigs_A83-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Verticall/wiki/images/example_3_painted_contigs_A83.png" alt="Example 3 painted contigs A83" width="100%"></picture></p>

You may have noticed that the contig painting was a bit more lined up in [[example 1|Illustrated example 1]] and [[example 2|Illustrated example 2]] than it is here. That's because the previous two examples were done with completed assemblies that had consistent starting positions, while this example's assemblies are made of short-read contigs.



## Distance

The [[mean distance|Columns-in-pairwise-tsv-file]] between these two isolates (using the entirety of their alignments) is 0.00304. This is similar to the value you'd get using [Mash](https://mash.readthedocs.io/en/latest/) (distance=0.00406) or [FastANI](https://github.com/ParBLiSS/FastANI) (identity=99.667%, distance=0.00333).

However, that distance includes the horizontally-acquired regions, so if we want the _vertical_ distance (i.e. the distance using only the vertically-inherited parts of the genome), it will be too high. Verticall's [[mean vertical distance|Columns-in-pairwise-tsv-file]] only uses the vertically-painted parts of the alignments and gives a much lower distance of 0.00006.