The first two columns indicate which pair of assemblies are being compared:
<ol start="1">
  <li><code>assembly_a</code></li>
  <li><code>assembly_b</code></li>
</ol>

The next three columns describe the minimap2 alignments between the two assemblies:
<ol start="3">
  <li><code>alignment_count</code>: the number of alignments.</li>
  <li><code>n50_alignment_length</code>: the N50 size of the alignments.</li>
  <li><code>aligned_fraction</code>: the fraction of assembly A which is covered by the alignments. E.g. 1.0 would indicate that the entirety of assembly A aligned to assembly B, 0.5 would indicate that half of the bases in assembly A aligned to assembly B, etc.</li>
</ol>

The next two columns describe the sliding windows used to build a distance distribution:
<ol start="6">
  <li><code>window_size</code>: the size of the sliding windows. Windows overlap by 99% of their length, so divide this value by 100 to get the step distance between adjacent windows.</li>
  <li><code>window_count</code>: the total number of windows in all alignments for this assembly pair.</li>
</ol>

