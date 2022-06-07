The `verticall matrix` command is part of the [[distance tree]] workflow. It takes the TSV file made by `verticall pairwise` and produces a [PHYLIP distance matrix](https://www.mothur.org/wiki/Phylip-formatted_distance_matrix).



## Example usage



## Important settings



## Full help output
```
usage: verticall matrix -i IN_FILE -o OUT_FILE
                        [--distance_type {mean,mean_window,median_window,peak_window,mean_vertical_window,median_vertical_window,mean_vertical}]
                        [--asymmetrical] [--no_jukes_cantor] [--multi {first,exclude,low,high}]
                        [--names NAMES] [-h] [--version]

produce a PHYLIP distance matrix

Required arguments:
  -i IN_FILE, --in_file IN_FILE  Filename of TSV created by vertical pairwise
  -o OUT_FILE, --out_file OUT_FILE
                                 Filename of PHYLIP matrix output

Settings:
  --distance_type {mean,mean_window,median_window,peak_window,mean_vertical_window,median_vertical_window,mean_vertical}
                                 Which distance to use in matrix (choose from mean, mean_window,
                                 median_window, peak_window, mean_vertical_window,
                                 median_vertical_window and mean_vertical, default: mean_vertical)
  --asymmetrical                 Do not average pairs to make symmetrical matrices (default: make
                                 matrices symmetrical)
  --no_jukes_cantor              Do not apply Jukes-Cantor correction (default: apply Jukes-Cantor
                                 correction)
  --multi {first,exclude,low,high}
                                 Behaviour when there are multiple results for a sample pair
                                 (default: first)
  --names NAMES                  Samples names to include in matrix (comma-delimited, default:
                                 include all samples)

Other:
  -h, --help                     Show this help message and exit
  --version                      Show program's version number and exit
```