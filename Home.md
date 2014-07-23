## Overview

This software suite offers tools for numerical panoramas manipulation. Mainly based on equirectangular mappings, the norama-suite tools are each designed to solve a single task on panoramas, in order to maintain a good modularity of the suite. A typical example is given by rectilinear mappings extraction from a entire equirectangular mapped image.

## Presentation

Each tool of the norama-suite are presented here considering the problem they solve as their documentation framework. A page is dedicated for each tool provided by the norama-suite.

Presentation : projection tools

[norama-eqr2gnomo](norama-eqr2gnomo) <br>
[norama-gnomo2eqr](norama-gnomo2eqr)

Presentation : transformation tools

[norama-rotate](norama-rotate)

## Dependencies

The norama-suite comes with the following dependencies : 

*   __OpenCV 2.4.6__<br />
    <[http://opencv.org/](http://opencv.org/)>

*   __libgnomonic__ - provided as sub-module <br />
    <[https://github.com/FoxelSA/libgnomonic](https://github.com/FoxelSA/libgnomonic)>

*   __libinter__ - provided as sub-module of libgnomonic <br />
    <[https://github.com/FoxelSA/libgnomonic](https://github.com/FoxelSA/libgnomonic)>


The documentation is generated using [doxygen](http://www.stack.nl/~dimitri/doxygen/). To generate the documentation, use the command : 

	make documentation

When documentation is generated, the previous one is preliminary removed.

## Compilation

To update norama-suite sub-modules, use the command : 

	git submodule update --init --recursive

To build the binaries using make, use the command : 

	make clean && make all

which compile automatically and recursively the sub-modules.