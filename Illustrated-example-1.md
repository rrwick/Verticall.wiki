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
This produces 126 alignments in total, but after a culling some redundant ones (e.g. a lower-scoring alignment that overlaps with a higher-scoring alignment), this was reduced to 74 alignments used by Verticall:
<p align="center"><picture><source srcset="https://github.com/rrwick/Verticall/wiki/images/example_1_alignments-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Verticall/wiki/images/example_1_alignments.png" alt="Example 1 alignments" width="100%"></picture></p>



## Initial distribution

Verticall automatically chose a window size of 9100 bp, and using a step of 91 bp, this resulted in a total of 50002 windows. Counting the number of differences in each of these windows produced this distribution:




## Smoothed distribution



## Partitioned distribution



## Painted alignments



## Painted contigs
