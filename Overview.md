While Verticall is typically run on a group of assemblies (see [[Distance tree workflow]] and [[ML tree workflow]]), pairwise assembly comparisons are at its core. So to really understand how Verticall works, it's best to think about a single pairwise comparison: assembly A vs assembly B.

The main steps involved in each pairwise comparison are:
1. [[Aligning the assemblies]]. Verticall first produces a set of alignments between homologous sequences in the two assemblies.
2. [[Building a distance distribution]]. Using a sliding window over the alignments, Verticall builds a distance distribution, i.e. a distribution of the genomic distance between the assemblies, depending on where the in alignments you look.
3. [[Smoothing the distance distribution]]. Verticall then smooths the distance distribution, identifies peaks and partitions it into vertical and horizontal regions.
4. [[Painting the alignments]]. The thresholds determined from the distribution are then used to 'paint' the alignments as either vertical or horizontal.
5. [[Painting the contigs]]. The 'paint' is then transferred back onto the contigs, so each region is classified as either vertical, horizontal or unaligned.

Each pairwise comparison produces a single line in Verticall's TSV output. See [[Columns in pairwise TSV file]] for a full description of that file. There are a number of different ways one can extract a distance value from this process – see [[Distance metrics]]. And in some cases, partitioning the distance distribution can be ambiguous, leading to multiple results for a single assembly pair – see [[Primary vs secondary results]].



