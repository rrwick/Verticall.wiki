This page describes in detail the logic behind by the [[Verticall pairwise]] command. While Verticall is typically run on a group of assemblies (see [[Distance tree workflow]] and [[Alignment tree workflow]]), pairwise comparisons are at the core of its analysis. So to understand how Verticall works, it's best to think about a single pairwise comparison: assembly A vs assembly B.

Briefly, Verticall uses a nonparametric approach to identify what parts of the assemblies are vertically-inherited or horizontally-inherited, relative to each other. This allows for a genomic distance that is less influenced (ideally not at all) by horizontal gene transfer. If you're interested in the nitty-gritty of how it works, read on!



## Toy example

This page uses this highly simplified toy example to illustrate the process:
```
assembly A: ACTCTCAGCGGAACTGCCGCTATGCTTTACACATACCGTAGGACGTAGGTGGGCCGATCTATCGCAGAA
assembly B: TGGTCTCAGAGGAACTGCCGCTATTTACACGTATCCGTAGGACGAACCTAAGCCGATCTATCTAGCC
```

See the illustrated example pages ([[1|Illustrated example 1]], [[2|Illustrated example 2]] and [[3|Illustrated example 3]]) for real assembly pairs.




## Step 1: align the assemblies

Verticall first produces a set of alignments between homologous sequences in the two assemblies using [minimap2](https://github.com/lh3/minimap2). For our toy example, we only get a single alignment:
```
 ACTCTCAGCGGAACTGCCGCTATGCTTTACACATA-CCGTAGGACGTAGGTGGGCCGATCTATCGCAGAA
   |||||| |||||||||||||   ||||||| || |||||||||| |  |  |||||||||||
TGGTCTCAGAGGAACTGCCGCTA---TTTACACGTATCCGTAGGACGAACCTAAGCCGATCTATCTAGCC
```

Each alignment has a [CIGAR string](https://samtools.github.io/hts-specs/SAMv1.pdf) that describes matches (`=`), mismatches (`X`), insertions (`I`) and deletions (`D`). Most of the operations described on this page work on CIGARs, with the actual sequences only returning in [Step 5](#step-5-paint-the-contigs). In our toy example, the CIGAR string looks like this: `6=1X13=3D7=1X2=1I10=1X1=2X1=2X11=`

Verticall then expands the CIGARs to make them easier to work with:
```
expanded CIGAR: ======X=============DDD=======X==I==========X=XX=XX===========
```

And it compresses the indels<sup>[1](#ignoreindels)</sup>, effectively treating each indel as a single difference regardless of size:
```
simplified CIGAR: ======X=============D=======X==I==========X=XX=XX===========
```

A simple way of quantifying the genomic distance would be to now count differences in the simplified CIGAR and divide by the length. For our toy example, this is 9 over 60, giving a distance of 0.15. This is similar to the concept of [gap-compressed identity](https://lh3.github.io/2018/11/25/on-the-definition-of-sequence-identity)<sup>[2](#identity)</sup>.

However, in our case, this distance is elevated by the cluster of five mismatches. What if those mismatches were horizontally-acquired, and we therefore want to exclude them from our genomic distance? This is the exact scenario Verticall was made for: identifying regions of the alignments that look different from the rest and masking them out of the distance calculation.



## Step 2: build a distance distribution

Using a sliding window over the simplified CIGARs, Verticall counts the differences in each window.

Here is our toy example using a window size of 12 and a step of 4, resulting in 13 windows<sup>[3](#windowsize)</sup>. The numbers give the difference count in each window:
```
  ======X=============D=======X==I==========X=XX=XX===========
1:━━━━━━━━━━━━      3:━━━━━━━━━━━━      5:━━━━━━━━━━━━
    1:━━━━━━━━━━━━      2:━━━━━━━━━━━━      4:━━━━━━━━━━━━
        0:━━━━━━━━━━━━      2:━━━━━━━━━━━━      1:━━━━━━━━━━━━
            1:━━━━━━━━━━━━      1:━━━━━━━━━━━━
                1:━━━━━━━━━━━━      4:━━━━━━━━━━━━
```

Using these per-window difference counts, Verticall can build a discrete distribution:
```
      ┃
      ┃
      ┃
      ┃  
      ┃  ┃     ┃
   ┃  ┃  ┃  ┃  ┃  ┃
  ──────────────────
   0  1  2  3  4  5
differences per window
```

While our toy example contains only a single alignment, most real assembly pairs will produce many alignments, and Verticall builds a single distribution using all alignments (not a separate distribution for each alignment).



## Step 3: smooth and partition the distribution

Our toy example is too small to demonstrate smoothing, and due to its simple nature, this distribution doesn't require smoothing. But for real cases, the distribution is typically noisy, especially as it extends to the right (higher difference counts), so Verticall smooths it to better identify peaks. It does this by conducting [kernel smoothing](https://en.wikipedia.org/wiki/Kernel_smoother) with an Epanechnikov kernel. However, instead of a constant [smoothing bandwidth](https://en.wikipedia.org/wiki/Kernel_density_estimation#Bandwidth_selection), Verticall uses a bandwidth that is a function of the distribution's x-axis. Specifically, the bandwidth is equal to _d_<sup><i>s</i></sup>, where _d_ is the difference count and _s_ is the value set by `--smoothing_factor` (default of 0.8, check out [this interactive plot](https://www.desmos.com/calculator/hb9yinuiab)). This has the effect of little-to-no smoothing on the left side of the distribution and an increasing amount of smoothing on the right side of the distribution. See the illustrated examples ([[1|Illustrated example 1]], [[2|Illustrated example 2]] and [[3|Illustrated example 3]]) for more information on smoothing.

Verticall then identifies peaks in the smoothed distribution by starting at local maxima (2 in our toy example) and broadening them to the local minima:
```
      ┃
      ┃
      ┃
      ┃  
      ┃  ┃     ┃
   ┃  ┃  ┃  ┃  ┃  ┃
  ──────────────────
   0  1  2  3  4  5
  ┗━━━━━━━━━━┛
    peak 1
    (77%)  ┗━━━━━━━┛
             peak 2
             (31%)
```
Each peak has an associated mass<sup>[4](#peakmass)</sup>, and Verticall chooses the one with the largest mass as the 'true' distance peak, i.e. the vertically-inherited part of the alignment<sup>[5](#closecall)</sup>.

Verticall then partitions the distribution into three categories: vertical (confidently part of the most-massive peak), horizontal (confidently _not_ part of the most-massive peak) and ambiguous (in between):
```
      ┃
      ┃
      ┃
      ┃  
      ┃  ┃     ┃
   ┃  ┃  ┃  ┃  ┃  ┃
  ──────────────────
   0  1  2  3  4  5
  ┗━━━━━━━┛   ┗━━━━┛
  vertical   horizontal

           ┗━┛
        ambiguous
```

While our toy example only has a horizontal partition to the right of the most-massive peak (i.e. too many differences), Verticall can also define horizontal partitions to the left (i.e. too few differences).

The exact rules for partitioning the smoothed distribution are as follows:
* Set 'high' and 'very-high' thresholds (_t_<sub>high</sub> and _t_<sub>v-high</sub>) to the right of the most-massive peak:
  * Starting at the local maximum in the most-massive peak (_max_<sub>peak</sub>), find the local minimum to the right (_min_<sub>right</sub>) and the local maximum to the right of that (_max_<sub>right</sub>).
  * _t_<sub>high</sub> is halfway between the peak and the minimum to the right: (_max_<sub>peak</sub> + _min_<sub>right</sub>) / 2
  * _t_<sub>v-high</sub> is halfway between the minimum to the right and the maximum to the right: (_min_<sub>right</sub> + _max_<sub>right</sub>) / 2
  * If there is no _min_<sub>right</sub> (i.e. the distribution decreases to zero on the right), then _t_<sub>high</sub> and _t_<sub>v-high</sub> are set to ∞.
* Set 'low' and 'very-low' thresholds (_t_<sub>low</sub> and _t_<sub>v-low</sub>) to the left of the most-massive peak:
  * Starting at the local maximum in the most-massive peak (_max_<sub>peak</sub>), find the local minimum to the left (_min_<sub>left</sub>) and the local maximum to the left of that (_max_<sub>left</sub>).
  * t<sub>low</sub> is halfway between the peak and the minimum to the left: (_max_<sub>peak</sub> + _min_<sub>left</sub>) / 2
  * t<sub>v-low</sub> is halfway between the minimum to the left and the maximum to the left: (_min_<sub>left</sub> + _max_<sub>left</sub>) / 2
  * If there is no _min_<sub>left</sub> (i.e. the distribution decreases to zero on the left), then _t_<sub>low</sub> and _t_<sub>v-low</sub> are set to -∞.
* Each difference-count (_d_) in the distribution is then labelled:
  * Horizontal: _d_ < _t_<sub>v-low</sub>
  * Ambiguous: _t_<sub>v-low</sub> ≤ _d_ < _t_<sub>low</sub>
  * Vertical: _t_<sub>low</sub> ≤ _d_ ≤ _t_<sub>high</sub>
  * Ambiguous: _t_<sub>high</sub> < _d_ ≤ _t_<sub>v-high</sub>
  * Horizontal: _t_<sub>v-high</sub> < _d_

In our toy example: _t_<sub>v-low</sub> = -∞, _t_<sub>low</sub> = -∞, _t_<sub>high</sub> = 2, _t_<sub>v-high</sub> = 3.5



## Step 4: paint the alignments

Now that each difference-count has a classification, we can apply those to our sliding windows (`V`=vertical, `A`=ambiguous, `H`=horizontal):
```
  ======X=============D=======X==I==========X=XX=XX===========
1:VVVVVVVVVVVV      3:AAAAAAAAAAAA      5:HHHHHHHHHHHH
    1:VVVVVVVVVVVV      2:VVVVVVVVVVVV      4:HHHHHHHHHHHH
        0:VVVVVVVVVVVV      2:VVVVVVVVVVVV      1:VVVVVVVVVVVV
            1:VVVVVVVVVVVV      1:VVVVVVVVVVVV
                1:VVVVVVVVVVVV      4:HHHHHHHHHHHH
```

To simplify things, it is easier to consider windows which have been trimmed so they are non-overlapping:
```
  ======X=============D=======X==I==========X=XX=XX===========
  VVVVVVVV                AAAA                HHHH
          VVVV                VVVV                HHHH
              VVVV                VVVV                VVVVVVVV
                  VVVV                VVVV
                      VVVV                HHHH
```

Now these window classifications can be 'painted' onto the CIGAR:
```
  ======X=============D=======X==I==========X=XX=XX===========
  VVVVVVVVVVVVVVVVVVVVVVVVAAAAVVVVVVVVVVVVHHHHHHHHHHHHVVVVVVVV
```

Ambiguous regions are then resolved based on their neighbours:
* Ambiguous regions surrounded on both sides by vertical regions are changed to vertical.
* Ambiguous regions that are adjacent to a horizontal region are changed to horizontal.
* Ambiguous regions at the start/end of an alignment are changed to match their neighbouring region.
* Ambiguous regions that span an entire alignment are conservatively changed to horizontal.

For our toy example, the ambiguous region resolves to vertical:
```
  ======X=============D=======X==I==========X=XX=XX===========
  VVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVHHHHHHHHHHHHVVVVVVVV
```

There are a number of different ways one can extract a distance value from this process – see [[[Columns in pairwise TSV file](https://github.com/rrwick/Verticall/wiki/Columns-in-pairwise-tsv-file)]] for descriptions. However, the most intuitive and useful is likely what Verticall calls the 'mean vertical distance': the number of differences in vertical regions over the total number of vertical positions. For our toy example this is: 4 / 48 = 0.0833. Since the horizontal region was more divergent than the rest of the sequence in this case, the mean vertical distance is less than the simple distance of 0.15 we got from our gap-compressed CIGAR.

If we are only interested in the distance between assemblies (e.g. for the [[Distance tree workflow]]), then we are finished! However, if we are interested in which regions of the assemblies are vertical or horizontal, then there is one more step...



## Step 5: paint the contigs

Since the positions of the painted CIGAR can be mapped back onto the original sequences, Verticall can now transfer the 'paint' back onto onto the contigs:
```
assembly A: ACTCTCAGCGGAACTGCCGCTATGCTTTACACATACCGTAGGACGTAGGTGGGCCGATCTATCGCAGAA
            UUVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVHHHHHHHHHHHHVVVVVVVVUUUUUU

assembly B: TGGTCTCAGAGGAACTGCCGCTATTTACACGTATCCGTAGGACGAACCTAAGCCGATCTATCTAGCC
            UUUVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVHHHHHHHHHHHHVVVVVVVVUUUUU
```
Note that in addition to vertical and horizontal (which came from the painted CIGAR) there is a third 'colour': unaligned (shown above as `U`). This indicates which regions of the assemblies were not covered by any of the pairwise alignments, i.e. sequences unique to just one of the assemblies.

This contig-level painting is needed for the [[Alignment tree workflow]], where we want to mask out parts of a whole-genome pseudo-alignment.



## TSV output

Each pairwise comparison carried out by the [[Verticall pairwise]] command produces a single line in the TSV output file. This file contains a lot of information about all the steps described above and is used by other Verticall commands: [[Verticall matrix]], [[Verticall mask]] and [[Verticall summary]]. See [[Columns in pairwise TSV file]] for a full description of that file.



## Footnotes

<a name="ignoreindels">1</a>: If you use the `--ignore_indels` option, Verticall will remove all indels from the CIGAR. This is useful for when you want to consider only SNVs or you don't trust indels in your assembly, e.g. when using a sequencing platform with a high rate of homopolymer indel errors.

<a name="identity">2</a>: Identity equals one minus distance. So to calculate distance (as Verticall does) you count the mismatches+indels in the CIGAR, while for identity you count the matches in the CIGAR.

<a name="windowsize">3</a>: This window size and step were chosen by me to make the example easy to understand. In real assembly pairs, Verticall dynamically chooses a window size which gives a target number of total windows (set by `--window_count`, default=50000), and it uses a window step equal to 1% of the window size.

<a name="peakmass">4</a>: Note that since the peaks share the local minima between them, the total mass of all peaks can exceed 100%.

<a name="closecall">5</a>: In some cases, the most-massive peak and second-most-massive peak might have similar mass – see [[Primary vs secondary results]] for more discussion on this.
