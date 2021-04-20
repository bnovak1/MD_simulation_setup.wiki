Build chosen library(ies) that come with LigninBuilder, sort structures by number of monomers, create GROMACS .top files for structures with desired sizes, energy minimize structures with GROMACS. Also see this [post](https://wp.me/p9QWVm-3x).

## scripts/sort_by_size.py

Sort structures by monomer number by creating subdirectiories in the input directory for each monomer number with symbolic links the original files in the input directory.

## scripts/size_lists.py

Create dictionary with lists of file names for each lignin size (number of monomers).  Write to a new file in the directory input called size_lists.json, and add to config.json.

## input/build.Snakefile

Build a set of lignin structures with specified sizes from specified Lignin Builder libraries, and sort structures by number of lignin monomers. Must run the size_listss rule before using input/minimize.Snakefile. Requires [Visual Molecular Dynamics (VMD)](https://www.ks.uiuc.edu/Research/vmd/), [LigninBuilder](https://github.com/jvermaas/LigninBuilder/tree/master/LigninBuilderPlugin), and [snakemake](https://snakemake.readthedocs.io/). Uses scripts/sort_by_size.py and scripts/size_lists.py.

## input/minimize.Snakefile

Minimize structures using GROMACS. Currently the size_listss rule in build.Snakefile must be
run to update config.json before using this Snakefile. Requires [Visual Molecular Dynamics (VMD)](https://www.ks.uiuc.edu/Research/vmd/), [TopoTools 1.6](https://github.com/akohlmey/topotools), and [snakemake](https://snakemake.readthedocs.io/). TopoTools 1.7 does not work. TopoTools 1.8 has not been tested.