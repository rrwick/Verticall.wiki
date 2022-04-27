The first two columns indicate which pair of assemblies are being compared:
<ol start="1">
  <li><code>assembly_a</code></li>
  <li><code>assembly_b</code></li>
</ol>

Note that there may be more than one line in the tsv for a given pair (see [[Primary vs secondary results]]).

The next three columns describe the minimap2 alignments between the two assemblies:
<ol start="3">
  <li><code>alignment_count</code>: the number of alignments.</li>
  <li><code>n50_alignment_length</code>: the N50 size of the alignments.</li>
  <li><code>aligned_fraction</code>: the fraction of assembly A which is covered by the alignments. E.g. 1.0 would indicate that the entirety of assembly A aligned to assembly B, 0.5 would indicate that half of the bases in assembly A aligned to assembly B, etc.</li>
</ol>

The next four columns describe the sliding windows across alignments and the resulting distance distribution:
<ol start="6">
  <li><code>window_size</code>: the size of the sliding windows. Windows overlap by 99% of their length, so dividing this value by 100 will give the step distance between adjacent windows.</li>
  <li><code>window_count</code>: the total number of windows in all alignments for this assembly pair.</li>
  <li><code>mean_window_distance</code>: the mean genomic distance using all windows (the mean number of differences per window divided by the window size).</li>
  <li><code>median_window_distance</code>: the <a href="https://en.wikipedia.org/wiki/Median#Interpolated_median">interpolated median</a> genomic distance of all windows (the interpolated median number of differences per window divided by the window size).</li>
</ol>

The next column describes the [[smoothed distance distribution|Distribution smoothing]]:
<ol start="10">
  <li><code>mass_peaks</code>: a comma-delimited list of all peaks in the smoothed distribution. Numbers are given as genomic distances (the number of differences per window divided by the window size).</li>
</ol>