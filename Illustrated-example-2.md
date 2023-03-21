This page illustrates the [[Verticall pairwise]] process using a real pair of assemblies:
* [INF357](https://www.ncbi.nlm.nih.gov/biosample/SAMEA3357260): a _Klebsiella pneumoniae_ isolate
* [KSB1_8D](https://www.ncbi.nlm.nih.gov/biosample/SAMEA3357320): a _Klebsiella variicola_ isolate where some parts of the genome have been replaced by _Klebsiella pneumoniae_ sequence

The second assembly (KSB1_8D) was also used in [[Illustrated example 1]]. There it was compared against a _K. variicola_ assembly, so its horizontally-acquired _K. pneumoniae_ content was more distant than its vertical content. This example is the opposite: it's compared against a _K. pneumoniae_ assembly, so its horizontally-acquired _K. pneumoniae_ content is closer than its vertical content.

While I went into lots of detail in [[Illustrated example 1]], I'll keep things a bit briefer here and in subsequent examples.



## Distribution

Here is the distance distribution with the smoothing and partitioning shown:
<p align="center"><picture><source srcset="https://github.com/rrwick/Verticall/wiki/images/example_2_distribution-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Verticall/wiki/images/example_2_distribution.png" alt="Example 2 distribution" width="70%"></picture></p>

Since this distribution doesn't have a local maximum to the right of the main peak, there are no _t_<sub>high</sub> and _t_<sub>v-high</sub> thresholds. This means Verticall isn't considering anything to be horizontal because too much divergence in this pair.

Also note the square-root transform on the x-axis. So while the right peak looks roughly twice as massive as the left peak, it's actually more than seven times as massive, because its bars are more densely packed.



## Painted alignments

<p align="center"><picture><source srcset="https://github.com/rrwick/Verticall/wiki/images/example_2_painted_alignments-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Verticall/wiki/images/example_2_painted_alignments.png" alt="Example 2 painted alignments" width="100%"></picture></p>



## Painted contigs

Here is INF357, the first assembly:
<p align="center"><picture><source srcset="https://github.com/rrwick/Verticall/wiki/images/example_2_painted_contigs_INF357-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Verticall/wiki/images/example_2_painted_contigs_INF357.png" alt="Example 2 painted contigs INF357" width="100%"></picture></p>

And here is KSB1_8D, the second assembly:
<p align="center"><picture><source srcset="https://github.com/rrwick/Verticall/wiki/images/example_2_painted_contigs_KSB1_8D-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Verticall/wiki/images/example_2_painted_contigs_KSB1_8D.png" alt="Example 2 painted contigs KSB1_8D" width="100%"></picture></p>



## Distance

The [[mean distance|Columns-in-pairwise-tsv-file]] between these two isolates (using the entirety of their alignments) is 0.04674. This is similar to the value you'd get using [Mash](https://mash.readthedocs.io/en/latest/) (distance=0.04472) or [FastANI](https://github.com/ParBLiSS/FastANI) (identity=95.275%, distance=0.04725).

However, that distance includes the horizontally-acquired regions, so if we want the _vertical_ distance (i.e. the distance using only the vertically-inherited parts of the genome), it will be too low. Verticall's [[mean vertical distance|Columns-in-pairwise-tsv-file]] only uses the vertically-painted parts of the alignments and gives a higher distance of 0.05182.