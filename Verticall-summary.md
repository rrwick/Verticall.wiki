The `verticall summary` command is an optional step to summary the painting of one assembly relative to all other assemblies. It takes the TSV file made by `verticall pairwise` and produces either:
* a tab-delimited table (printed to stdout) which shows the number of vertical, horizontal and unaligned paintings.
* an interactive plot visualising the table data


## Example usage

To produce a table:
```bash
verticall summary -i verticall.tsv -a assemblies/abc.fasta
```

To produce an interactive plot:
```bash
verticall summary -i verticall.tsv -a assemblies/abc.fasta --plot
```




## Example plot

<p align="center"><picture><img src="https://github.com/rrwick/Verticall/wiki/images/summary.png" alt="Verticall summary plot" width="80%"></picture></p>



## Full help output

```
usage: verticall summary -i IN_FILE -a ASSEMBLY [--all] [--plot] [--vertical_colour VERTICAL_COLOUR]
                         [--horizontal_colour HORIZONTAL_COLOUR] [--ambiguous_colour AMBIGUOUS_COLOUR]
                         [-h] [--version]

summarise regions for one assembly

Required arguments:
  -i IN_FILE, --in_file IN_FILE    Filename of tsv created by vertical pairwise
  -a ASSEMBLY, --assembly ASSEMBLY
                                   Filename of assembly to be summarised

Settings:
  --all                            Output one line for all assembly positions (default: omit redundant
                                   adjacent lines)
  --plot                           Instead of outputting a table, display an interactive plot (default:
                                   False)

Colours:
  --vertical_colour VERTICAL_COLOUR
                                   Hex colour for vertical inheritance (default: #4859a0)
  --horizontal_colour HORIZONTAL_COLOUR
                                   Hex colour for horizontal inheritance (default: #c47e7e)
  --ambiguous_colour AMBIGUOUS_COLOUR
                                   Hex colour for ambiguous inheritance (default: #c9c9c9)

Other:
  -h, --help                       Show this help message and exit
  --version                        Show program's version number and exit
```