## Overview

This software suite offers tools for numerical panoramas manipulation. Mainly based on equirectangular mapping, the norama-suite tools are designed to apply a specific task on panorama each, in order to maintain a good modularity of the suite. A typical example is given by rectilinear mapping extraction using high order interpolation method to ensure panorama quality.

## Presentation

## Dependencies and compilation

The norama-suite require the GNU gcc compiler and make to build the binaries. Detailed dependencies can be found in [COPYRIGHT.md](COPYRIGHT.md) file. The documentation is generate using doxygen through make.

To build the binaries using make, use the command : 

	make clean && make all

To generate the documentation, use the command : 

	make documentation

When documentation is generated, the previous one is preliminary removed.