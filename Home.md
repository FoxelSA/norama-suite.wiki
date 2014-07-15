## Overview

This software suite offers tools for numerical panoramas manipulation. Mainly based on equirectangular mapping, the norama-suite tools are each designed to apply a specific task on panorama, in order to maintain a good modularity of the suite. A typical example is given by rectilinear mapping extraction using high order interpolation method to ensure panorama quality.

## Presentation

Each tools of norama-suite is designed to solve a specific problem. The different tools are presented through their own context.

## Dependencies and compilation

The norama-suite require the GNU gcc compiler and make to build the binaries. Detailed dependencies can be found copyright file. The documentation is generate using doxygen through make.

To build the binaries using make, use the command : 

	make clean && make all

When documentation is generated, the previous one is preliminary removed.