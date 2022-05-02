## Introduction

This page describes a mini-study I did to examine the effect of assembly fragmentation on Verticall results. Specifically, I wanted to answer this question: What is a good target contig N50 for assemblies that are to be used in Verticall? I.e. do assemblies with a contig N50 below a certain value produce inferior results in Verticall?

To examine this, I used eight _E. coli_ chromosomes with completed assemblies: [MINF_1A](https://www.ncbi.nlm.nih.gov/nuccore/NZ_LR890326.1), [MINF_9A](https://www.ncbi.nlm.nih.gov/nuccore/NZ_LR890334.1), [MSB1_1A](https://www.ncbi.nlm.nih.gov/nuccore/NZ_LR890288.1), [MSB1_1D](https://www.ncbi.nlm.nih.gov/nuccore/NZ_LR898868.1), [MSB1_4E](https://www.ncbi.nlm.nih.gov/nuccore/NZ_LR890693.1), [MSB1_8B](https://www.ncbi.nlm.nih.gov/nuccore/NZ_LR890536.1), [MSB1_8G](https://www.ncbi.nlm.nih.gov/nuccore/NZ_LR890603.1) and [MSB2_1A](https://www.ncbi.nlm.nih.gov/nuccore/NZ_LR890410.1). These genomes have a range of relatedness, as shown in this pairwise Verticall tree made with the completed assemblies:
<p align="center"><img src="https://github.com/rrwick/Verticall/wiki/images/fragmentation_tree.png" alt="Assembly fragmentation tree" width="50%"></p>

These genomes also have some amount of horizontally acquired content – up to ~10% as determined by Verticall.


## Methods

To produce fragmented assemblies, I started with the set of eight complete chromosomes and did the following:
* Identify the assembly with the highest N50.
* Take the largest contig in that assembly and split it at a random position.
* Repeat the above two steps until the mean N50 of all eight genomes was below a target value.

This process was carried out for 24 target N50 values evenly spaced on a log scale: 100, 158, 251, 398, 631, 1000, 1585, 2512, 3981, 6310, 10000, 15849, 25119, 39811, 63096, 100000, 158489, 251189, 398107, 630957, 1000000, 1584893, 2511886 and 3981072. This produced 24 sets of eight assemblies, the first with an N50 of ~100, the second with an N50 of ~158, etc.

I then ran [[Verticall pairwise]] on each set of assemblies. This gave 56 pairwise comparisons (8<sup>2</sup> minus 8 self-vs-self) from which I took the [[mean vertical distance|Distance metrics]].

## Results and discussion

<p align="center"><img src="https://github.com/rrwick/Verticall/wiki/images/fragmentation_distance_vs_n50.png" alt="Assembly fragmentation distance vs N50" width="70%"></p>

The above plot shows pairwise distance vs assembly N50. There are 56 lines, each representing an ordered pair of assemblies.


## Conclusions
