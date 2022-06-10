This page illustrates the [[Verticall pairwise]] process using a real pair of assemblies:
* [INF208](https://www.ncbi.nlm.nih.gov/biosample/SAMEA3357147): a _Klebsiella variicola_ isolate
* [KSB1_8D](https://www.ncbi.nlm.nih.gov/biosample/SAMEA3357320): a _Klebsiella variicola_ isolate where some parts of the genome have been replaced by _Klebsiella pneumoniae_ sequence

_Klebsiella_ genomes engage in a lot of homologous recombination, even across species boundaries, making them good to use in Verticall demonstrations!

Both assemblies are completed, which doesn't change how Verticall works (see [[Effect of assembly fragmentation]]) but helps to make for cleaner contig-painting plots.

Many of the plots shown on this page are edited versions of the plots made by the [[Verticall view]] command:
```
verticall view -i assemblies --names Klebsiella_variicola_KSB1_8D,Klebsiella_variicola_INF208
```



## Alignments

Verticall executed these commands to generate the alignments:
```bash
minimap2 -k15 -w10 -d KSB1_8D.mmi KSB1_8D.fasta
minimap2 -c -t 1 --eqx -x asm20 KSB1_8D.mmi INF208.fasta
```
This produces 126 raw alignments in total, but Verticall culls redundant ones (e.g. a lower-scoring alignment that overlaps with a higher-scoring alignment) resulting in 74 used alignments:
<p align="center"><picture><source srcset="https://github.com/rrwick/Verticall/wiki/images/example_1_alignments-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Verticall/wiki/images/example_1_alignments.png" alt="Example 1 alignments" width="90%"></picture></p>



## Initial distribution

Verticall automatically chose a window size of 9000 bp and a step of 90 bp, resulting in a total of 50601 windows. Counting the number of differences in each of these windows produced this distribution:
<p align="center"><picture><source srcset="https://github.com/rrwick/Verticall/wiki/images/example_1_distribution-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Verticall/wiki/images/example_1_distribution.png" alt="Example 1 distribution" width="80%"></picture></p>

While this might superficially look like a histogram of continuous data, it's not! It's a discrete distribution of difference counts per 9000 bp window: 0/9000, 1/9000, 2/9000, etc. Zooming in reveals that this more clearly:
<p align="center"><picture><source srcset="https://github.com/rrwick/Verticall/wiki/images/example_1_distribution_zoomed-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Verticall/wiki/images/example_1_distribution_zoomed.png" alt="Example 1 distribution zoomed" width="80%"></picture></p>

I often find this distributions a bit easier to view using a square-root transformation on the x-axis:
<p align="center"><picture><source srcset="https://github.com/rrwick/Verticall/wiki/images/example_1_distribution_sqrt-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Verticall/wiki/images/example_1_distribution_sqrt.png" alt="Example 1 distribution sqrt" width="80%"></picture></p>

You can do this in [[Verticall view]] with the `--sqrt_distance` option. Just remember that this means bars of the distribution are more densely packed as you go to the right, so the distribution has more mass on the right than it might appear.



## Smoothed distribution

<p align="center"><picture><source srcset="https://github.com/rrwick/Verticall/wiki/images/example_1_distribution_smoothed-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Verticall/wiki/images/example_1_distribution_smoothed.png" alt="Example 1 distribution smoothed" width="80%"></picture></p>



## Partitioned distribution

<p align="center"><picture><source srcset="https://github.com/rrwick/Verticall/wiki/images/example_1_distribution_partitioned-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Verticall/wiki/images/example_1_distribution_partitioned.png" alt="Example 1 distribution partitioned" width="80%"></picture></p>



## Painted alignments

<p align="center"><picture><source srcset="https://github.com/rrwick/Verticall/wiki/images/example_1_painted_alignments_with_amb-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Verticall/wiki/images/example_1_painted_alignments_with_amb.png" alt="Example 1 painted alignments with ambiguous" width="100%"></picture></p>


<p align="center"><picture><source srcset="https://github.com/rrwick/Verticall/wiki/images/example_1_painted_alignments-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Verticall/wiki/images/example_1_painted_alignments.png" alt="Example 1 painted alignments" width="100%"></picture></p>


<p align="center"><picture><source srcset="https://github.com/rrwick/Verticall/wiki/images/example_1_distribution_resolved-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Verticall/wiki/images/example_1_distribution_resolved.png" alt="Example 1 distribution resolved" width="80%"></picture></p>



## Painted contigs

<p align="center"><picture><source srcset="https://github.com/rrwick/Verticall/wiki/images/example_1_painted_contigs_INF208-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Verticall/wiki/images/example_1_painted_contigs_INF208.png" alt="Example 1 painted contigs INF208" width="100%"></picture></p>

<p align="center"><picture><source srcset="https://github.com/rrwick/Verticall/wiki/images/example_1_painted_contigs_KSB1_8D-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Verticall/wiki/images/example_1_painted_contigs_KSB1_8D.png" alt="Example 1 painted contigs KSB1_8D" width="100%"></picture></p>
