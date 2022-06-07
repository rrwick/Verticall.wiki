The `verticall summary` command is an optional step in the [[distance tree]] workflow. It takes the TSV file made by `verticall pairwise` and produces either a table or an interactive plot showing which regions of a given assembly are vertical, horizontal or unaligned to the other assemblies.



## Example usage



## Important settings



## Full help output
```
usage: verticall summary -i IN_FILE -a ASSEMBLY [--all] [--plot]
                         [--vertical_colour VERTICAL_COLOUR]
                         [--horizontal_colour HORIZONTAL_COLOUR]
                         [--ambiguous_colour AMBIGUOUS_COLOUR] [-h] [--version]

summarise regions for one assembly

Required arguments:
  -i IN_FILE, --in_file IN_FILE  Filename of tsv created by vertical pairwise
  -a ASSEMBLY, --assembly ASSEMBLY
                                 Filename of assembly to be summarised

Settings:
  --all                          Output one line for all assembly positions (default: omit
                                 redundant adjacent lines)
  --plot                         Instead of outputting a table, display an interactive plot
                                 (default: False)

Colours:
  --vertical_colour VERTICAL_COLOUR
                                 Hex colour for vertical inheritance (default: #4859a0)
  --horizontal_colour HORIZONTAL_COLOUR
                                 Hex colour for horizontal inheritance (default: #c47e7e)
  --ambiguous_colour AMBIGUOUS_COLOUR
                                 Hex colour for ambiguous inheritance (default: #c9c9c9)

Other:
  -h, --help                     Show this help message and exit
  --version                      Show program's version number and exit
```