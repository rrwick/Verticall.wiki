* Requirements:
  * An assembly for each of your genomes in FASTA format.
    * Sample names are taken from the assembly filenames – e.g. `Sample_123.fasta` is good, `assembly.fasta` is bad.
    * The assemblies cannot contain ambiguous bases. You can use [[Verticall repair]] to split contigs at ambiguous bases if necessary.
  * A reference sequence in FASTA format.
    * Naming this `Reference.fasta` is recommended.
    * The reference must contain only one sequence and cannot contain ambiguous bases.
  * A whole-genome pseudo-alignment in FASTA format.
    * This must contain the full reference sequence – i.e. both variant and invariant sites must be included.
    * If you have reads for your genomes, a `clean.full.aln` alignment file from [Snippy](https://github.com/tseemann/snippy) works well.
    * If you don't have reads for your genomes, the `generate_ska_alignment.py` script in [Gubbins]