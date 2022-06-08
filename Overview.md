While Verticall is typically run on a group of assemblies (see [[Distance tree workflow]] and [[ML tree workflow]]), pairwise comparisons are at the core of its analysis. So to understand how Verticall works, it's best to think about a single pairwise comparison: assembly A vs assembly B.

The steps below describe the process carried out by [[Verticall pairwise]] for a pair of assemblies, using a toy example to illustrate the process. See the illustrated examples ([[1|Illustrated example 1]], [[2|Illustrated example 2]] and [[3|Illustrated example 3]]) for real assembly pairs.



## Step 1: align the assemblies

Verticall first produces a set of alignments between homologous sequences in the two assemblies using [minimap2](https://github.com/lh3/minimap2). This gives a [CIGAR string](https://samtools.github.io/hts-specs/SAMv1.pdf) for each alignment that includes matches (`=`), mismatches (`X`), insertions (`I`) and deletions (`D`).

For our toy example, let's pretend that minimap2 makes a single alignment with a CIGAR of: `6=1X13=3D7=1X2=1I10=1X1=2X1=2X11=`

Verticall then expands the CIGARs to make them easier to work with:
```
======X=============DDD=======X==I==========X=XX=XX=========== (expanded CIGAR)
```

And it compresses the indels<sup>[1](#ignoreindels)</sup>, effectively treating each indel as a single difference regardless of size:
```
======X=============D=======X==I==========X=XX=XX=========== (simplified CIGAR)
```
Note that each position of a simplified CIGAR can be mapped back onto the contigs of the two assemblies, a fact that will be important in step 5.

A simple way of quantifying the genomic distance would be to now count differences in the simplified CIGAR and divide by the length. For our toy example, this is 9 over 60, giving a distance of 0.15. This is similar to the concept of [gap-compressed identity](https://lh3.github.io/2018/11/25/on-the-definition-of-sequence-identity)<sup>[2](#identity)</sup>.

However, in our case, this distance is significantly elevated by a cluster of five mismatches. What if those were horizontally-acquired, and we therefore don't want to consider them in our genomic distance? This is the problem Verticall aims to fix: identifying regions of the alignments that look different from the rest and masking them out of the distance calculation. Read on!



## Step 2: build a distance distribution

Using a sliding window over the simplified CIGARs, Verticall builds a distance distribution, i.e. a distribution of the genomic distance between the assemblies depending on where in the alignments you look.

Here is our toy example using a window size of 12 and a step of 4, resulting in 13 windows. The numbers give the difference count in each window:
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


## Step 3: smooth and partition the distribution

For this toy example, the distribution works as-is and doesn't require smoothing. But for real cases, there is often a fair bit of noise in the distribution, and so it is smoothed at this point. See the illustrated examples ([[1|Illustrated example 1]], [[2|Illustrated example 2]] and [[3|Illustrated example 3]]) for how this looks.

Verticall then identifies peaks in the smoothed distribution by starting at local maxima (2 in the toy example) and broadening them to the local minima:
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
Each peak has an associated mass<sup>[3](#peakmass)</sup>, and Verticall chooses the one with the largest mass as the 'true' distance peak, i.e. the vertically-inherited part of the alignment<sup>[4](#closecall)</sup>.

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
  vertical  horizontal

           ┗━┛
        ambiguous
```
The specific rules for partitioning the smoothed distribution are as follows:
* Set 'high' and 'very-high' thresholds to the right of the most-massive peak:
  * Starting at the local maximum in the most-massive peak (max<sub>peak</sub>), identify the local minimum to the right (min<sub>right</sub>) and the local maximum to the right of that (max<sub>right</sub>).
  * The 'high' threshold (t<sub>high</sub>) is defined as halfway between the peak and the minimum to the right: (max<sub>peak</sub> + min<sub>right</sub>) / 2
  * The 'very-high' threshold (t<sub>very-high</sub>) is defined as halfway between the minimum to the right and the maximum to the right: (min<sub>right</sub> + max<sub>right</sub>) / 2
  * If there is no min<sub>right</sub> value (i.e. the distribution decreases to zero on the right), then t<sub>high</sub> and t<sub>very-high</sub> are set to ∞.
* Set 'low' and 'very-low' thresholds to the left of the most-massive peak:
  * Starting at the local maximum in the most-massive peak (max<sub>peak</sub>), identify the local minimum to the left (min<sub>left</sub>) and the local maximum to the left of that (max<sub>left</sub>).
  * The 'low' threshold (t<sub>low</sub>) is defined as halfway between the peak and the minimum to the left: (max<sub>peak</sub> + min<sub>left</sub>) / 2
  * The 'very-low' threshold (t<sub>very-low</sub>) is defined as halfway between the minimum to the left and the maximum to the left: (min<sub>left</sub> + max<sub>left</sub>) / 2
  * If there is no min<sub>left</sub> value (i.e. the distribution decreases to zero on the left), then t<sub>low</sub> and t<sub>very-low</sub> are set to -∞.
* Each distance-count (d) in the distribution is then labelled:
  * Horizontal: d < t<sub>very-low</sub>
  * Ambiguous: t<sub>very-low</sub> ≤ d < t<sub>low</sub>
  * Vertical: t<sub>low</sub> ≤ d ≤ t<sub>high</sub>
  * Ambiguous: t<sub>high</sub> < d ≤ t<sub>very-high</sub>
  * Horizontal: t<sub>very-high</sub> < d


## Step 4: paint the alignments

The thresholds determined from the distribution are then used to 'paint' the alignments as either vertical or horizontal.

```
======X=============D=======X==I==========X=XX=XX===========
VVVVVVVV                AAAA                HHHH
        VVVV                VVVV                HHHH
            VVVV                VVVV                VVVVVVVV
                VVVV                VVVV
                    VVVV                HHHH
```

```
======X=============D=======X==I==========X=XX=XX===========
VVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVV            VVVVVVVV
                                        HHHHHHHHHHHH

```

There are a number of different ways one can extract a distance value from this process – see [[Distance metrics]] for a full description. However, the most intuitive and useful is likely what Verticall calls the 'mean vertical distance'.

For our toy example: (4 differences in vertical regions) / (48 total vertical positions) = 0.0833


## Step 5: paint the contigs

The 'paint' is then transferred back onto the contigs, so each region is classified as either vertical, horizontal or unaligned.



Each pairwise comparison produces a single line in Verticall's TSV output. See [[Columns in pairwise TSV file]] for a full description of that file. There are a number of different ways one can extract a distance value from this process – see [[Distance metrics]]. And in some cases, partitioning the distance distribution can be ambiguous, leading to multiple results for a single assembly pair – see [[Primary vs secondary results]].


## Footnotes

<a name="ignoreindels">1</a>: If you use the `--ignore_indels` option, Verticall will remove all indels from the CIGAR. This is useful for when you want to consider only SNVs or you don't trust indels in your assembly, e.g. when using a sequencing platform with a high rate of homopolymer indel errors.

<a name="identity">2</a>: Identity equals one minus distance. So to calculate distance (as Verticall does) you count the mismatches/indels in the CIGAR, while for identity you count the matches in the CIGAR.

<a name="peakmass">3</a>: Note that since the peaks share the local minima between them, the total mass of all peaks can exceed 100%.

<a name="closecall">4</a>: In some cases, the most-massive peak and second-most-massive peak might have similar mass – see [[Primary vs secondary results]] for more discussion on this.
