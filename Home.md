## Overview

This software suite offers tools for numerical panoramas manipulation. Mainly based on equirectangular mappings, the norama-suite tools are each designed to solve a single task on panoramas, in order to maintain a good modularity of the suite. A typical example is given by rectilinear mappings extraction from a entire equirectangular mapped image.

## Presentation

Each tool of the norama-suite are presented here considering the problem they solve as their documentation framework. A page is dedicated for each tool provided by the norama-suite.

Presentation : projection tools

[norama-eqr2gnomo](norama-eqr2gnomo) <br>
[norama-gnomo2eqr](norama-gnomo2eqr)

Presentation : transformation tools

[norama-rotate](norama-rotate)

## Dependencies and compilation

The norama-suite require the GNU gcc compiler and make to build the binaries. Library dependencies can be found in the [copyright](https://github.com/FoxelSA/norama-suite/blob/master/COPYRIGHT.md) file. The documentation is generate using doxygen through make.

To initialize library sub-modules, use the command : 

	git submodule update --init --recursive

To build the binaries using make, use the command : 

	make clean && make all

To generate the documentation, use the command : 

	make documentation

When documentation is generated, the previous one is preliminary removed.