[[Verticall pairwise]] produces a [TSV file](https://en.wikipedia.org/wiki/Tab-separated_values) which contains a lot of information and is in turn used by other Verticall commands. This page describes each of the columns in this file.

Columns 1 and 2 indicate which pair of assemblies are being compared:
<ol start="1">
  <li><code>assembly_a</code>: sample name of assembly A (taken from the assembly's filename).</li>
  <li><code>assembly_b</code>: sample name of assembly B (taken from the assembly's filename)</li>
</ol>

Note that there may be more than one line in the tsv for a given pair (see [[Primary vs secondary results]]).

Columns 3–6 describe the minimap2 alignments between the two assemblies:
<ol start="3">
  <li><code>alignment_count</code>: the number of alignments.</li>
  <li><code>n50_alignment_length</code>: the N50 size of the alignments.</li>
  <li><code>aligned_fraction</code>: the fraction of assembly A which is covered by the alignments. E.g. 1.0 would indicate that the entirety of assembly A aligned to assembly B, 0.5 would indicate that half of the bases in assembly A aligned to assembly B, etc.</li>
  <li><code>mean_distance</code>: the mean genomic distance over all regions of the alignments. Equivalent to 1–ANI, so provides similar information to a tool such as <a href="https://github.com/ParBLiSS/FastANI">FastANI</a>.</li>
</ol>

Columns 7–10 describe the sliding windows across alignments and the resulting distance distribution:
<ol start="7">
  <li><code>window_size</code>: the size of the sliding windows. Windows overlap by 99% of their length, so dividing this value by 100 will give the step distance between adjacent windows.</li>
  <li><code>window_count</code>: the total number of windows in all alignments for this assembly pair.</li>
  <li><code>mean_window_distance</code>: the mean genomic distance using all windows (the mean number of differences per window divided by the window size).</li>
  <li><code>median_window_distance</code>: the <a href="https://en.wikipedia.org/wiki/Median#Interpolated_median">interpolated median</a> genomic distance of all windows (the interpolated median number of differences per window divided by the window size).</li>
</ol>

Column 11 describes the [[smoothed distance distribution|Pairwise assembly comparison#step-3-smooth-and-partition-the-distribution]]:
<ol start="11">
  <li><code>mass_peaks</code>: a comma-delimited list of all peaks in the smoothed distribution. Numbers are given as genomic distances (the number of differences per window divided by the window size).</li>
</ol>

The preceding columns are all unique to each pairwise comparison. I.e. they will be the same whether the result is primary or secondary. The following columns are based off a particular mass peak, and will differ between primary and secondary results. See [[Primary vs secondary results]] for more info.

Columns 12–14 describe the mass peak the following columns are based on:
<ol start="12">
  <li><code>result_level</code>: either "primary" or "secondary". Each assembly pair will have one primary result. Most pairs will not have a secondary result, but some might. Two or more secondary results are rare but possible.</li>
  <li><code>peak_window_distance</code>: the genomic distance of this peak. Will be equal to one of the values in the mass_peaks column.</li>
  <li><code>peak_mass</code>: the mass associated with this peak. Primary results will have the largest mass for the pair.</li>
</ol>

Columns 15 and 16 describe the [[alignment painting|Painting alignments]]:
<ol start="15">
  <li><code>alignments_vertical_fraction</code>: the fraction of the alignments painted vertical (expressed as a percentage).</li>
  <li><code>alignments_horizontal_fraction</code>: the fraction of the alignments painted horizontal (expressed as a percentage).</li>
</ol>

Columns 17–20 provide [[genomic distances|Distance metrics]] based on the vertically painted regions of the alignments:
<ol start="17">
  <li><code>mean_vertical_window_distance</code>: the mean of all vertically painted windows in the alignments.</li>
  <li><code>median_vertical_window_distance</code>: the <a href="https://en.wikipedia.org/wiki/Median#Interpolated_median">interpolated median</a> of all vertically painted windows in the alignments.</li>
  <li><code>mean_vertical_distance</code>: the mean of all vertically painted regions in the alignments. This is the default distance taken by Verticall matrix.</li>
  <li><code>r/m</code>: the number of genomic differences in horizontally painted regions divided by the number of genomic differences in vertically painted regions.</li>
</ol>

Columns 21–26 give an overview of the [[contig painting|Painting contigs]] for each assembly:
<ol start="21">
  <li><code>assembly_a_vertical_fraction</code>: the fraction of assembly A painted vertical (expressed as a percentage).</li>
  <li><code>assembly_a_horizontal_fraction</code>: the fraction of assembly A painted horizontal (expressed as a percentage).</li>
  <li><code>assembly_a_unaligned_fraction</code>: the fraction of assembly A painted unaligned (expressed as a percentage).</li>
  <li><code>assembly_b_vertical_fraction</code>: the fraction of assembly B painted vertical (expressed as a percentage).</li>
  <li><code>assembly_b_horizontal_fraction</code>: the fraction of assembly B painted horizontal (expressed as a percentage).</li>
  <li><code>assembly_b_unaligned_fraction</code>: the fraction of assembly B painted unaligned (expressed as a percentage).</li>
</ol>

Columns 27–32 describe the [[contig painting|Painting contigs]] in detail for each assembly. These columns can be quite lengthy, especially when the assemblies contain many contigs:
<ol start="27">
  <li><code>assembly_a_vertical_regions</code>: regions of assembly A painted vertical (expressed as a comma-delimited list of contig:start-end).</li>
  <li><code>assembly_a_horizontal_regions</code>: regions of assembly A painted horizontal (expressed as a comma-delimited list of contig:start-end).</li>
  <li><code>assembly_a_unaligned_regions</code>: regions of assembly A painted unaligned (expressed as a comma-delimited list of contig:start-end).</li>
  <li><code>assembly_b_vertical_regions</code>: regions of assembly B painted vertical (expressed as a comma-delimited list of contig:start-end).</li>
  <li><code>assembly_b_horizontal_regions</code>: regions of assembly B painted horizontal (expressed as a comma-delimited list of contig:start-end).</li>
  <li><code>assembly_b_unaligned_regions</code>: regions of assembly B painted unaligned (expressed as a comma-delimited list of contig:start-end).</li>
</ol>

